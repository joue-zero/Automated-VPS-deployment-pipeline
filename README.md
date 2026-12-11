<div align="center">

# Automated VPS Deployment Pipeline

**Push to `main`, and GitHub Actions tests, builds, ships and health-checks a Dockerized Node.js API on a VPS behind Cloudflare.**

[![Build, Test, Deploy](https://github.com/joue-zero/Automated-VPS-deployment-pipeline/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/joue-zero/Automated-VPS-deployment-pipeline/actions/workflows/deploy.yml)
![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-reverse%20proxy-D22128?logo=apache&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Full%20(strict)-F38020?logo=cloudflare&logoColor=white)

[Live endpoint](https://api.nagar.fun) | [Health check](https://api.nagar.fun/health)

</div>

![CI/CD flow: push, test, build, deploy, health check, rollback or success](docs/diagrams/cicd-flow.svg)

## What this demonstrates

| Skill | Evidence |
|---|---|
| CI/CD with GitHub Actions | Three chained jobs (`test`, `build-and-push`, `deploy`) in [`deploy.yml`](.github/workflows/deploy.yml), triggered on push to `main` or manually |
| Test gate before release | `npm test` (Jest + Supertest) must pass before an image is built; see [`app.test.js`](app.test.js) |
| Containerization | Multi-stage, non-root image with a `HEALTHCHECK`: [`Dockerfile`](Dockerfile), [`.dockerignore`](.dockerignore) |
| Image tagging and registry | Images pushed to Docker Hub as `sha-<short commit>` and `latest` via `docker/metadata-action` |
| Deployment automation over SSH | Pull, swap container, probe `/health` in one remote script (`appleboy/ssh-action`) |
| Failure handling | A `failure()`-conditioned rollback step restarts the previous image tag (see [Limitations](#limitations) for its status) |
| Reverse proxy and TLS | Apache vhost with a Cloudflare Origin Certificate, TLS 1.2/1.3 only, HTTP to HTTPS redirect, security headers: [`nagar.fun.conf`](nagar.fun.conf) |
| Edge security | Cloudflare proxy in Full (strict) mode, firewall limited to Cloudflare ranges (host-side, see [Security model](#security-model)) |
| Secrets hygiene | Credentials only via GitHub Actions secrets; `.env` files ignored by git and Docker |

## Request path

![Request path: user, Cloudflare, UFW firewall, Apache, container](docs/diagrams/request-path.svg)

1. The browser opens an HTTPS connection to Cloudflare, which serves its own edge certificate.
2. Cloudflare connects to the VPS over HTTPS. In Full (strict) mode it validates the origin certificate.
3. The host firewall only admits ports 80 and 443 from Cloudflare IP ranges, so requests that skip Cloudflare never reach Apache.
4. Apache terminates TLS and proxies `/` and `/health` to `http://localhost:3000`, where the container is listening.

## Deploy flow

The workflow is [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). It runs on every push to `main` and on manual dispatch.

1. **`test`**: checkout, Node 20 with npm cache, `npm ci`, `npm test`. If this fails, the later jobs are skipped.
2. **`build-and-push`**: logs in to Docker Hub, generates tags (`sha-<short commit>` and `latest`), builds the image from the [`Dockerfile`](Dockerfile) and pushes it.
3. **`deploy`**: SSHs to the VPS with a key from secrets and runs one script:
   - `docker login` and `docker pull <image>:latest`
   - `docker stop app` and `docker rm app` (errors ignored, so the first deploy works)
   - `docker run -d --name app --restart unless-stopped -p 3000:3000 -e APP_VERSION=<commit SHA> <image>:latest`
   - `sleep 10`, then `curl -f http://localhost:3000/health || exit 1`
4. **Rollback**: a second step in the same job has `if: failure()`. It runs only when an earlier step in the `deploy` job failed, which includes the health check. It stops and removes `app`, then starts `<image>:sha-<github.event.before>`, the tag of the commit before the push. If that image cannot be started it prints a manual-intervention message.

The container also carries its own `HEALTHCHECK` (`wget` against `/health` every 30 seconds), so `docker ps` shows health status on the host. The pipeline does not read it; the deploy decision rests on the `curl` probe.

## Security model

**TLS.** Two separate TLS hops. Browser to Cloudflare uses Cloudflare's certificate. Cloudflare to Apache uses a Cloudflare Origin Certificate (`SSLCertificateFile` and key paths in [`nagar.fun.conf`](nagar.fun.conf)), with Cloudflare set to Full (strict) so the origin certificate is validated. Apache accepts TLS 1.2 and 1.3 only, with ECDHE AES-GCM cipher suites, and session tickets off. Port 80 answers with a 301 to HTTPS. Apache to Node is plain HTTP over loopback.

**Response headers set by Apache.** `Strict-Transport-Security` (one year, `includeSubDomains`), `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`. `X-Powered-By` is removed.

**Firewall.** The author's setup restricts ports 80 and 443 to Cloudflare's published IP ranges with UFW, so the origin cannot be reached directly. These rules live on the server, not in this repository, so they are not verifiable from the code here (see [Limitations](#limitations)).

**Container.** The runtime image is `node:20-alpine`, runs as a non-root user (`appuser`), and contains only production dependencies and `app.js`. Tests and `.git` are excluded by `.dockerignore`.

**Secrets.** No credentials are in the code. The workflow reads them from GitHub Actions secrets. `.env` and `.env.*` are in `.gitignore`, and `.env` is in `.dockerignore`.

## Required GitHub secrets

Set these under Settings, Secrets and variables, Actions. No repository variables are used.

| Secret | Used for |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub login, and the image name (`<username>/devops-project-1`) |
| `DOCKERHUB_TOKEN` | Docker Hub login in the runner and on the VPS |
| `VPS_HOST` | SSH target for the deploy and rollback steps |
| `USERNAME` | SSH user on the VPS |
| `VPS_SSH_KEY` | Private key for that SSH user |

## Run locally

```bash
git clone https://github.com/joue-zero/Automated-VPS-deployment-pipeline
cd Automated-VPS-deployment-pipeline
npm ci
npm test
npm start            # listens on :3000
```

```bash
curl http://localhost:3000/        # {"status":"ok","version":"1.0.0"}
curl http://localhost:3000/health  # {"healthy":true}
```

With Docker:

```bash
docker build -t vps-pipeline-demo .
docker run --rm -p 3000:3000 -e APP_VERSION=local vps-pipeline-demo
```

## Reproduce the full pipeline

1. Fork the repository and create a Docker Hub account and access token.
2. Prepare a Linux VPS with Docker, and a user that can run `docker` and accepts your SSH key.
3. Install Apache and enable the modules the vhost needs: `ssl`, `proxy`, `proxy_http`, `headers`, `rewrite`, `setenvif`.
4. Put a Cloudflare Origin Certificate and key at the paths in [`nagar.fun.conf`](nagar.fun.conf), replace `nagar.fun` with your domain, and enable the site.
5. In Cloudflare, proxy the DNS record and set SSL/TLS to Full (strict).
6. On the VPS firewall, allow SSH, and allow 80 and 443 only from [Cloudflare's IP ranges](https://www.cloudflare.com/ips/).
7. Add the five secrets above to your fork.
8. Push to `main` (or run the workflow manually) and watch the Actions tab.

## Limitations

This is a single-host demo, and some parts are weaker than a pitch would suggest. Known gaps, all from reading the code:

- **Rollback has not been shown to work.** The workflow run that was meant to test it failed in the `test` job, so `deploy` never ran. Reading the script also raises problems: the rollback tag uses `github.event.before` (a full 40-character SHA) while `docker/metadata-action` `type=sha` tags default to the short form, so the tag likely does not match. The previous image is never pulled by SHA on the VPS, and `github.event.before` is empty on manual runs. The rollback step also does not re-check `/health`.
- **Not zero downtime.** The old container is stopped before the new one starts, so there is a gap of a few seconds on every deploy.
- **Deploys pull `latest`, not the SHA.** Two quick pushes can race, and the deployed image is not pinned to the tested commit.
- **Firewall and server setup are not in the repo.** UFW rules, the deploy user's permissions and the Cloudflare settings are described, not codified. There is no Terraform or Ansible.
- **Port 3000 is published on all interfaces** (`-p 3000:3000`), although Apache proxies to localhost. Docker publishes ports around UFW rules, so binding to `127.0.0.1:3000:3000` would be safer.
- **No rate limiting in the Apache config.** There is no `mod_ratelimit` or similar directive in [`nagar.fun.conf`](nagar.fun.conf).
- **Health-check logs are not silenced.** The first `CustomLog` line has no condition, so `/health` is still logged, and every request is logged twice.
- **Thin test suite.** Two Jest tests cover the two routes. No linting, image scanning or smoke test against the public URL.
- **Every push to `main` deploys**, including documentation-only changes, because the workflow has no path filter.
- **The pipeline's health probe runs on the VPS against localhost**, so it does not exercise Cloudflare, Apache or TLS.

## Project layout

```
.
├── app.js                    Express app: GET / and GET /health
├── app.test.js               Jest + Supertest tests
├── Dockerfile                Multi-stage, non-root build with HEALTHCHECK
├── nagar.fun.conf            Apache vhosts (80 redirect, 443 proxy to :3000)
├── .github/workflows/
│   └── deploy.yml            test, build-and-push, deploy, rollback
└── docs/diagrams/            Architecture and flow diagrams (SVG)
```
