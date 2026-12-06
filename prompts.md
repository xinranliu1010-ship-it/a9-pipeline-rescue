# prompts.md — using Claude as a log reader (A9)

`CLAUDE.md` tells Claude to **explain failures, not fix them**. Every fix in this repo was written by hand
and shipped through its own pull request. Below: what I asked, what came back, and what it got right/wrong.

---

## Prompt 1 — reading the first red run

> This is the first run of the inherited pipeline and it went red. Here is `gh run view <id> --log-failed`.
> Which step failed, which exact line proves it, and what is the most likely cause? Don't fix it.
>
> ```
> Lint  Run ruff check portal  portal/app.py:13:8: F401 [*] `json` imported but unused
> Lint  Run ruff check portal  Found 1 error.
> Lint  Run ruff check portal  ##[error]Process completed with exit code 1.
> ```

**Answer:** Lint failed at `ruff check portal`. The proving line is `portal/app.py:13:8: F401 ... imported but
unused`; `portal/ruff.toml` selects the `F` rule family, so pyflakes findings are errors rather than warnings and
`ruff` exits 1. Because `test` declares `needs: lint`, nothing downstream even starts — the single unused import
on line 13 gates the whole pipeline.

**Right:** the rule-family reasoning (why `F401` is fatal here and not a warning) and the `needs: lint` knock-on
effect, which explained why five jobs showed as skipped rather than failed.

---

## Prompt 2 — the failure that never turns anything red

> The brief says one of the seven planted failures never turns anything red, and that I should find it by
> checking the pipeline's behaviour against what the environment setup promised. `setup_a9.sh` step 4 says it
> creates "dev (automatic) and prod (waits for YOUR approval)". Here is `deliver.yml` and the output of
> `gh api repos/<me>/a9-pipeline-rescue/environments`. What does the pipeline actually do?

**Answer:** The two environments that exist are `dev` and `prod`, and `prod` is the one carrying
`protection_rules=required_reviewers`. But `deploy-prod` in `deliver.yml` declares `environment: name: production`.
GitHub silently creates an unknown environment on first use with **no** protection rules, so the job binds to a
brand-new unprotected `production` and deploys straight to the prod Cloud Run service. Nothing is red; the
approval gate the setup promised is simply not in the path. The evidence is the absence of a log — the run's
deployment history never enters "Waiting for review" and
`gh api .../actions/runs/<id>/pending_deployments` returns `[]`.

**Right:** that the absence of a "Waiting for review" state is itself the evidence, and that GitHub auto-creates
unknown environments instead of failing — which is exactly why this one is silent.

**Wrong / needed correcting:** the first read suggested only renaming the environment in `deliver.yml`. That
leaves the stray unprotected `production` environment sitting in the repo, still usable by any future workflow.
The fix has to delete it too (`gh api -X DELETE .../environments/production`).
