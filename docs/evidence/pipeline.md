# Evidence: pipeline runs

All runs are of `.github/workflows/ci.yml`. CI (`lint`, `validate`, `test` per service,
`integration`, `build` per service) runs on every push and pull request; `deploy` runs only on a
push to `main` and only after all CI jobs passed on the same commit.

## A successful CD run on `main`

PR #13 merged to `main` as `79c06ed`, 2026-11-26:
https://github.com/habo212/Ass1_devops/actions/runs/45826684254

Every job is green, including `deploy`
(https://github.com/habo212/Ass1_devops/actions/runs/45826684254/job/139933415201), which pushed
`ghcr.io/habo212/gymlog-<service>:79c06ed…`, updated both Container Apps, waited until both
`/health` reported the new SHA, and uploaded the UI. Checked again on 2026-11-29:

```
$ curl https://hrahal-ieu2024-workouts.thankfulhill-5d393d7d.germanywestcentral.azurecontainerapps.io/health
{"db":"ok","status":"ok","version":"79c06ed5126545b7c7abf4d07316f99726992ada"}
$ curl https://hrahal-ieu2024-records.thankfulhill-5d393d7d.germanywestcentral.azurecontainerapps.io/health
{"db":"ok","status":"ok","version":"79c06ed5126545b7c7abf4d07316f99726992ada"}
```

## A failed run that was fixed

The first CD run, after PR #6 merged to `main` on 2026-11-22:
https://github.com/habo212/Ass1_devops/actions/runs/44973732036 (attempt 1 failed, attempt 2 passed).

- **What failed:** all CI jobs passed, then `deploy` stopped at the `azure/login` step
  (https://github.com/habo212/Ass1_devops/actions/runs/44973732036/job/137059148392).
- **Cause:** Azure only accepts the GitHub OIDC token if its subject matches the federated
  credential on the pipeline identity exactly. The setup script had written the subject as
  `repo:habo212/Ass1_devops:ref:refs/heads/main`, but GitHub now puts the owner and repo IDs in it:
  `repo:habo212@183027300/Ass1_devops@1391417514:ref:refs/heads/main`. The two didn't match, so
  Azure refused the sign-in. Nothing was deployed, so the running apps were not affected.
- **Fix:** the federated credential was updated to the real subject and the run was re-run
  (attempt 2, green). So the next setup doesn't repeat the mistake, PR #7 (`f38225e`) makes
  `infra/azure-setup.sh` build the subject from the GitHub API instead of typing it by hand. Its
  CD run passed first time: https://github.com/habo212/Ass1_devops/actions/runs/44976538187
