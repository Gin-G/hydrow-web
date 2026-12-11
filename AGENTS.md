# AGENTS.md

Hydrow Web: a self-hosted Flask dashboard over the undocumented Hydrow mobile API, with Redis-backed server-side sessions so the browser never sees a bearer token. Live at `hydrow.nickknows.net`.

Project status, goals and the open to-do list live in [IDEA.md](IDEA.md). The IdeaBRD tracker app reads and writes that file, so keep its YAML frontmatter (`status`, `progress`) and the `## Todos` checkbox list format intact when you edit it, and tick or add to-dos there when your change completes or creates one.

## Stack

- Python 3.12, Flask 3, Flask-Session (Redis), requests, gunicorn (pinned in `hydrow/requirements.txt`)
- Jinja2 templates; Chart.js loaded from cdnjs
- Upstream API: `https://v2.api.prod.hydrow-external.net`
- Image `ncging/hydrow-dashboard` on Docker Hub; Helm chart (app + Redis + ingress); ArgoCD auto-sync

## Layout

```
hydrow.py                  standalone CLI client (login/workouts/progress/leaderboard/profile/members); not in the image
hydrow/wsgi.py             create_app() + ProxyFix(x_for=2) for Cloudflare -> Traefik -> svclb
hydrow/app/__init__.py     app factory, Redis session config, silenced loggers
hydrow/app/routes.py       page routes + /api/* JSON proxy to the Hydrow API (duplicates the CLI client)
hydrow/app/templates/      dashboard, workout, rower pages
hydrow/app/static/         CSS
Dockerfile                 multi-stage, non-root, gunicorn on 8000
helm/                      Deployment, Service, Ingress, Redis Deployment/Service
```

## Setup

```
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r hydrow/requirements.txt
```

Env vars read by the app: `SECRET_KEY` (required; `os.environ["SECRET_KEY"]` raises if unset), `REDIS_URL` (default `redis://localhost:6379/0`), `SECURE_COOKIE` (default `true`). The image also reads `WORKERS` (gunicorn workers, default 2).

`SECRET_KEY` must come from the environment or a secret store and must never be committed.

## Build

```
docker build -t hydrow-dashboard .
```

## Test

No test suite in this repo; CI only builds the image.

## Run locally

No documented local dev path (README is an open to-do). From the code, something like this should work, with a local Redis:

```
cd hydrow
SECRET_KEY=<random> SECURE_COOKIE=false REDIS_URL=redis://localhost:6379/0 \
  gunicorn --bind 127.0.0.1:8000 wsgi:application
```

`SECURE_COOKIE=false` is needed over plain HTTP or the session cookie is never sent back. Logging in needs real Hydrow credentials.

CLI: `python hydrow.py login <email> <password>` stores tokens in `~/.hydrow_token.json`; see the docstring at the top of `hydrow.py` for other commands.

## Deploy

- `.github/workflows/build.yaml`: on PRs to `main` it builds only. On push to `main` it builds and pushes `<DOCKER_USER>/hydrow-dashboard:{sha-<7>,latest}`, then `yq`-bumps `.app.image` in `helm/values.yaml` and pushes a `[skip ci]` commit to `main`.
- ArgoCD auto-syncs the chart from `helm/` (per IDEA.md). The Argo Application itself is not defined in this repo.
- Ingress: nginx class, cert-manager `letsencrypt-cloudflare`, external-dns targeting the Cloudflare tunnel.

## Conventions

- Never log credentials or tokens. `create_app` deliberately silences werkzeug/urllib3/requests and the app logger.
- Keep Hydrow bearer tokens server-side in the session; browser JS talks only to `/api/*` on this app.
- New upstream calls go through `_proxy_get` / `_community_get` in `routes.py`, which handle token refresh and safe error messages.

## Gotchas

- `helm/templates/hydrow-web-deployment.yaml` currently hardcodes `SECRET_KEY` as a literal env value. Open to-dos: move it to a real Secret and rotate the key. Do not copy or reuse that value anywhere.
- No health probes or resource requests/limits on the app or Redis. Redis has no PVC, so sessions are lost on restart.
- The CI bump commits to `main`; pull before pushing.
- `wsgi.py`'s ProxyFix `x_for=2` assumes the exact proxy chain in production. Revisit it if the ingress path changes.
- `/api/records` and `/api/calendar` are proxied but have no UI yet.

## Other docs

- [IDEA.md](IDEA.md): status, architecture summary, to-dos
- No README or other docs yet.
