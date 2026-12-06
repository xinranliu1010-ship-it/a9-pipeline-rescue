# a9-pipeline-rescue

**ADSP 31011 Cloud-Native Data Engineering · Assignment 9: Pipeline Rescue · xinran6**

Seven planted failures found, each filed as its own `type:bug` issue and fixed by its own pull request with
`Closes #N`, then one change taken from `main` to prod behind an approval gate and released.

| | |
|---|---|
| Green run | [47702503121](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/actions/runs/47702503121) — Lint, Test, Build, Deploy dev, Deploy prod, Release all green, 6m 24s |
| Release | [v0.2.17](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/releases/tag/v0.2.17) — notes list every bug-fix PR |
| Board | [A9 Pipeline Rescue](https://github.com/users/xinranliu1010-ship-it/projects/1) |
| Prod | https://a9-xinranliu1010-ship-portal-prod-5onoezd7jq-uc.a.run.app |
| Dev | https://a9-xinranliu1010-ship-portal-dev-5onoezd7jq-uc.a.run.app |
| Log-reading prompts | [`prompts.md`](prompts.md) |
| Raw evidence | [`evidence/`](evidence/) |

## The seven planted failures

| # | Stage that went red | Issue | PR | Root cause |
|---|---|---|---|---|
| 1 | Lint | [#2](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/2) | [#3](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/3) | `portal/app.py:13` — unused `import json`, and `ruff.toml` selects `F`, so F401 exits 1 |
| 2 | Test | [#4](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/4) | [#5](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/5) | `portal/app.py:53` — RBAC tuple included `analyst`, so `mask()` was dead code and every role saw raw e-mail |
| 3 | Build | [#6](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/6) | [#7](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/7) | `deliver.yml:19-21` — no `id-token: write`, so Workload Identity Federation had no OIDC token to exchange |
| 4 | Deploy dev | [#8](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/8) | [#9](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/9) | `portal/Dockerfile:14` — gunicorn bound `:5000` while Cloud Run probes `$PORT` (8080) |
| 5 | Deploy dev (smoke) | [#10](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/10) | [#11](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/11) | `deliver.yml:109` — probed `/health`; the app served only `/healthz` |
| 6 | **nothing — silent** | [#14](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/14) | [#16](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/16) | `deliver.yml:122` — environment named `production`; the protected one is `prod`, so prod shipped **unapproved** |
| 7 | Release | [#15](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/15) | [#17](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/17) | `deliver.yml:19-21` — `contents: read`, but `gh release create` writes a tag and a release → HTTP 403 |

Failure 6 is the one that never turns anything red. GitHub creates an unknown environment on first use **with no
protection rules**, so the job named *"Deploy prod (needs approval)"* bound to a brand-new unprotected
`production` and deployed with nobody asked. Evidence, captured before and after the fix, is in
[`evidence/`](evidence/): `pending_deployments` was `[]` and the job took 30s; afterwards it sat in `waiting`
until I approved it, and Deploy prod did not start until 4m24s after Deploy dev finished.

---

## Two notes for the grader

### 1. `/healthz` cannot answer through a `*.run.app` URL — so the smoke tests probe `/health`

Assignment Part 3 asks for `/healthz` from the prod URL. **Google Front End intercepts the exact path `/healthz`
on `*.run.app` hostnames**; the request never reaches the container, so no application code can answer it. This is
platform behaviour, not a defect in the handed-over code. Filed and fixed as [#12](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/issues/12) /
[#13](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/13), with evidence from two independent networks:

- the 404 is Google's own error page and arrives with **no `server: Google Frontend` header**, unlike `/nope`,
  `/healthz/`, `/HEALTHZ` and `/login`, which all reach Flask;
- Cloud Run's request log lists all of those paths but **never exact `/healthz`**;
- an unrelated Cloud Run service in the same project behaves identically.

The health check therefore lives on **two** paths — `@app.route("/healthz")` and `@app.route("/health")`, one
handler — and both smoke tests probe `/health`. `/healthz` still exists and `test_healthz_is_ok` still passes
against it in CI, where no Google frontend sits in between.

```
$ curl -s https://a9-xinranliu1010-ship-portal-prod-5onoezd7jq-uc.a.run.app/health
{"host":"localhost","status":"ok","target":"prod"}
```

### 2. Why the dev smoke-test line looks unchanged

Diffing the final `deliver.yml` against the starting point shows the dev smoke line apparently untouched:

```
start:  curl -fsS "$URL/health"
final:  curl -fsS "$URL/health"
```

**It was fixed twice, and the two fixes cancel out in the text.** The history is real:

- [#11](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/11) (`9bf263c`) changed it to `/healthz`, the route the app served — that is the fix for
  planted failure 5.
- [#13](https://github.com/xinranliu1010-ship-it/a9-pipeline-rescue/pull/13) (`9099444`) changed it back to `/health` **after** adding a `/health` route to the app,
  because of the Google Front End behaviour above.

So the string is the same but the meaning is the opposite: at the start the app served no `/health` at all, and
now it deliberately does, with `test_health_alias_is_ok` covering it. The check was not weakened — it still
requires a 200 and a real JSON body from the deployed revision. The prod smoke line *is* visibly changed
(`/healthz` → `/health`) for the same reason.

---

## Pipeline

```
pull request  ->  lint -> test                                   (CI only: nothing deploys from a PR)
push to main  ->  lint -> test -> build -> dev -> [approval] -> prod -> release
```

One image is built per commit and the **same digest** is promoted to dev and prod; nothing is rebuilt. (The
Cloud Run revisions report a different digest than the Build summary because the pushed artefact is an OCI image
*index* and Cloud Run pins its `linux/amd64` child — `903dab16…` → `967e6292…`.)

Authentication to Google Cloud is keyless: there are no service-account keys anywhere in this repository. GitHub
proves its identity with a short-lived OIDC token, and the provider is fenced to this repository by the attribute
condition `assertion.repository=='xinranliu1010-ship-it/a9-pipeline-rescue'`.

## AI use

Claude (Claude Code) was used as a log reader and as a writing pair, per [`CLAUDE.md`](CLAUDE.md), which
instructs it to explain failures and not to fix them. Every change was made one root cause per pull request.
[`prompts.md`](prompts.md) records the prompts, what Claude got right, and where it was wrong and had to be
corrected.
