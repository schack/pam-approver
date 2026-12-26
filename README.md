# pam-approver

[![CD Pipeline](https://github.com/schack/pam-approver/actions/workflows/cd.yml/badge.svg)](https://github.com/schack/pam-approver/actions/workflows/cd.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/schack/pam-approver/badge)](https://scorecard.dev/viewer/?uri=github.com/schack/pam-approver)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13345/badge)](https://www.bestpractices.dev/projects/13345)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/13345/baseline)](https://www.bestpractices.dev/projects/13345)

Mobile-friendly approver UI for Google Cloud Privileged Access Manager (PAM).

A **single-page app**: nginx serves static HTML/JS/CSS; the browser talks
directly to the PAM REST API using a Google OAuth access token. No backend
state, no database, no server-side credentials.

It exists because the Google Cloud console's PAM approver view is painful on a
phone. This is a thumb-friendly card UI an on-call approver can act on from
their pocket.

<p align="center">
  <img src="docs/pam-approver-mobile.png"
       alt="pam-approver on a phone: a pending PAM grant card showing requester, roles, duration and a reason field with Deny / Approve buttons"
       width="320">
</p>

## How it fits together

```
 ┌──────┐    HTTPS    ┌──────────────┐    Bearer token    ┌──────────────────────┐
 │      │ ──────────▶ │ pam-approver │     direct call    │  privilegedaccess    │
 │ user │   (IAP)     │    nginx     │ ─────────────────▶ │  manager.googleapis  │
 │      │ ◀────────── │    static    │                    │  .com                │
 └──────┘    HTML/JS  └──────────────┘                    └──────────────────────┘
                          │
                          │  loads
                          ▼
                  accounts.google.com/gsi/client   (OAuth in browser)
```

- **IAP** sits in front of the nginx pod and gates access to the static asset
  bundle. It does *not* protect the API calls; those go from the user's
  browser straight to googleapis.com.
- **Auth:** Google Identity Services token client runs in the browser,
  popup-based. Returns a 1h access token scoped to `cloud-platform`.
  No refresh tokens.
- **Per-user authorisation** is enforced by Google IAM on the PAM API:
  approvers see / can act on grants their account has `pam.grants.approve`
  on. The app does not gate anything on its own.

## Approving grants

Each pending grant card has a reason field next to Approve / Deny. Whether a
reason is mandatory follows the entitlement's own setting,
`approvalWorkflow.manualApprovals.requireApproverJustification` on the PAM
entitlement:

- **Required** (`true`): the field is marked *required*; Approve/Deny is blocked
  (with an inline validation message) until at least 3 characters are entered.
- **Optional** (`false` or unset, PAM's default): the field shows *(optional)*
  and Approve/Deny works with it left empty. An empty reason is sent as-is; PAM
  accepts it.

The app reads this flag from the `entitlements:search` response, so the UI
matches each entitlement automatically, with no per-app configuration.

## Required environment

Read at container startup by `entrypoint.sh`, baked into `/config.js`:

| Var               | Required | Description                                                         |
|-------------------|----------|---------------------------------------------------------------------|
| `OAUTH_CLIENT_ID` | yes      | Google OAuth 2.0 client ID (Web application). Public; not a secret. |
| `PAM_PROJECTS`    | yes      | Comma-separated GCP project IDs to scan for entitlements.           |
| `HOSTED_DOMAIN`   | recommended | Workspace domain. Passed as OAuth `hd` hint and re-checked client-side after sign-in. |

## OAuth client setup

Create **one OAuth client per environment**, never share a client between
local dev and production. A dev client allowed on `localhost` can be abused
by anything that can serve content on `localhost:8080` on a developer's
laptop (rogue npm dev server, browser extension, vulnerable local tool); a
production client must not have that surface.

Configure the **OAuth consent screen** once (APIs & Services → OAuth consent
screen) with at least the `https://www.googleapis.com/auth/cloud-platform`
scope, User type **Internal**. Then create a client per environment:

<details><summary>Per-environment client steps (dev / prod)</summary>

**`pam-approver (dev)`: local testing**

1. **APIs & Services → Credentials → Create credentials → OAuth client ID**
2. Application type: **Web application**, name `pam-approver (dev)`
3. **Authorised JavaScript origins**: `http://localhost:8080`
   *(add other dev hostnames here if you have them)*
4. **Authorised redirect URIs**: leave empty (token client uses popups)
5. Copy the client ID into your local `.env`

**`pam-approver (prod)`: cluster deployment**

1. Same as above, but name `pam-approver (prod)`
2. **Authorised JavaScript origins**: only your production hostname,
   e.g. `https://pam.example.com`. **No localhost.**
3. Ship the client ID via the pod env (`OAUTH_CLIENT_ID`) — a ConfigMap is
   fine since it's public (the `k8s/` sample sets it in `kustomization.yaml`),
   or use your secret manager if you'd rather keep it out of git.

</details>

The client ID is technically public (it ships in `/config.js`), so it's not
a secret, but treating it like one keeps it out of git and out of dev
laptops.

## Container image

Published to GitHub Container Registry, **multi-arch** (`linux/amd64` +
`linux/arm64`):

```bash
# latest build of the default branch
docker pull ghcr.io/schack/pam-approver:latest

# or pin by digest for deploys (immutable)
docker pull ghcr.io/schack/pam-approver@sha256:<digest>
```

Tags: `latest` and the CalVer release (e.g. `2026.6.0`, plus the `2026.6`
minor alias) move only when a [release](https://github.com/schack/pam-approver/releases)
is published, so each maps to a changelog entry; `main` and `sha-<git-sha>`
track the latest commit for testing. The `sha256-*.sig` / `sha256-*.att`
entries GHCR lists are the cosign signature and SBOM/provenance attestations,
**not** images; pull by a real tag or by `@sha256:<digest>`, never the
`:sha256-…` tag GHCR shows in its install box.

Each image bakes its build identity into `/version.json` (`version` is the
release CalVer tag on releases, or the branch/PR name otherwise; `revision`
is the commit SHA). The web UI shows it in the footer, linking to the matching
GitHub release or commit. Local builds without version arguments show `dev`
without a link.

Images are keyless-signed via GitHub OIDC; verify before deploy:

```bash
cosign verify ghcr.io/schack/pam-approver:latest \
  --certificate-identity-regexp '^https://github.com/schack/pam-approver/\.github/workflows/cd\.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Each published [release](https://github.com/schack/pam-approver/releases) also
carries signed file assets (SBOM, image digest, and a cosign-signed
`checksums.txt`); see
[SECURITY.md](SECURITY.md#verifying-release-artifacts) for how to verify them.

## Tests

No npm install; the suites run with tooling that's already on the machine
(POSIX `sh`, Node's built-in test runner, and Docker for the header + lint
checks). CI runs them as the `test` job in `.github/workflows/cd.yml`, which
gates the image build on every push and PR (the build `needs: test`).

```bash
sh tests/entrypoint_test.sh      # entrypoint.sh env validation + config.js render
node --test                      # pure helpers in public/app.js
sh tests/nginx_headers_test.sh   # built image serves correct Content-Type per route
docker run --rm -i hadolint/hadolint < Dockerfile   # Dockerfile lint (zero warnings)
```

## Run locally

Copy the example env file and fill in real values:

```bash
cp .env.example .env
$EDITOR .env
```

Then bring it up with Compose, which builds from source and runs with the same
hardened runtime intended for production (read-only rootfs, dropped Linux
capabilities, no privilege escalation):

```bash
docker compose up --build
```

To run the published image instead of building from source:

```bash
docker run --rm -p 8080:8080 --env-file .env ghcr.io/schack/pam-approver:latest
```

Open <http://localhost:8080>. Use `localhost`, **not** `127.0.0.1`: Google
treats them as different origins, and the dev OAuth client only allows the
`localhost` one. Click sign-in and complete the popup.

`.env` is gitignored. You'll need an OAuth client whose **Authorised
JavaScript origins** include `http://localhost:8080`.

## Deploy to Kubernetes

Sample manifests for **GKE** behind the Gateway API with IAP in front live in
[`k8s/`](k8s/): a hardened Deployment, a `ClusterIP` Service, a Gateway API
`HTTPRoute`, and the GKE `GCPBackendPolicy` (IAP) and `HealthCheckPolicy`,
wired together with kustomize. They are a starting point, not a drop-in — edit
the placeholder hostname, OAuth client ID and project list first. See
[`k8s/README.md`](k8s/README.md) for what to change and how to apply.

## Security posture

- **CSP** is strict: `default-src 'none'`, only the specific Google origins
  needed for sign-in and PAM API. `frame-ancestors 'none'` blocks
  clickjacking.
- **`X-Frame-Options: DENY`**, `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: no-referrer`, `Permissions-Policy: camera=()...` set on
  every response.
- **OAuth `hd`** is enforced by Google during the OAuth dance and re-checked
  client-side from the verified userinfo response after sign-in.
- **No long-lived secrets.** No client secret needed for SPA OAuth. No
  refresh tokens. Access tokens are 1h, held in `sessionStorage`
  (cleared when the tab closes).
- **CORS / CSRF**: not applicable; the browser uses Bearer-token requests
  directly to `*.googleapis.com`. There are no cookies on the data path.
- **Input validation in `entrypoint.sh`** rejects env values containing
  characters that could escape the JS string literals in `/config.js`.
- **nginx** runs as the unprivileged `nginx` user (uid 101); listens on 8080;
  hides Server token; rate-bounds request body to 8 KB; healthcheck on
  `/healthz`.
- **Build** is multi-stage and hadolint-clean; the Tailwind CLI download is
  SHA-256 verified. The final image is a pinned nginx alpine-slim base plus our
  static files (~21 MB), pinned by **tag and digest** so Dependabot can't drift
  it onto the larger Debian variant. Published **multi-arch** (`linux/amd64` +
  `linux/arm64`); the runtime has no compiled code, so the arm64 variant is the
  same static files on the per-arch base.
- **Dependency updates.** Base images and GitHub Actions are kept current by
  Dependabot (`.github/dependabot.yml`, 21-day cooldown). Tailwind is the
  standalone CLI binary rather than the npm package, which Dependabot can't
  track, so the `Update Tailwind CSS` workflow
  (`.github/workflows/tailwind-update.yml`) runs weekly and opens a PR when a
  newer release clears the same 21-day cooldown, bumping the version and both
  per-arch SHA-256 hashes after verifying them against the release's published
  checksums.

## What's intentionally not here

- Server-side audit logging: PAM Cloud Audit Logs already record every
  approve/deny with the actor's email and the reason.

## Known limitations

How the app discovers pending grants is deliberately simple, and that
simplicity comes with trade-offs:

- **The project list is manual.** Discovery scans exactly the projects listed
  in `PAM_PROJECTS` (baked into `/config.js` at container start). There is no
  PAM API to enumerate every entitlement an approver can act on across an
  organisation, so the list has to be maintained by hand. A new project with
  entitlements stays invisible until someone updates `PAM_PROJECTS` and
  redeploys.
- **Project-scope entitlements only.** Every request targets
  `projects/{project}/locations/global/entitlements/...`. PAM entitlements can
  also live at folder and organisation scope
  (https://cloud.google.com/iam/docs/pam-overview); grants under those are not
  discovered.
