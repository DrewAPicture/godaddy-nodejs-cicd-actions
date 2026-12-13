---
name: review-loop
description: Run a godaddy-nodejs-cicd-actions PR through the review loop (this repo only). Each round uses the code-review skill, then fixes critical and important findings, and rounds repeat until one comes back clean. Then merge. Use when asked to "run it through the review loop" or to review, fix and merge a PR in this repo.
---

# The review loop

Every PR in this repo goes through this loop (see `AGENTS.md`). If Drew says "run it through the review loop", that also approves the merge at the end. Nothing else needs asking, except the items under "Stop and ask Drew".

## Steps

1. **Start from a working PR.** Before pushing, run `actionlint` (with shellcheck) over `.github/workflows/`, the same check `lint.yml` runs in CI. Deploy logic can't run against the real Hosting API here (no token), so when a change touches the `Deploy` step, extract its `run:` script, point `API` at a local mock server that answers the endpoints it calls (`GET /apps`, `POST /apps/{id}/imports`, `GET .../imports/{id}`, `POST /apps/{id}/deployments`, `GET .../deployments/{id}`, `GET /apps/{id}/status`), and run it inside a throwaway git repo with `GITHUB_OUTPUT` and `GITHUB_STEP_SUMMARY` pointing at temp files. Check the zip's contents and the outputs. Say which checks couldn't run instead of skipping silently.
2. **Each round runs in a subagent.** Give it the PR number, the branch, what the PR does and these rules. It runs the `code-review` skill at level `high` on the diff against `main`.
3. **The same subagent fixes every critical or important finding.** It checks that each one is real, fixes it, re-runs the checks from step 1 on what it touched, then commits and pushes to the PR branch. It reports the findings and the fixes, lists the nits and optional findings without fixing them, and gives the pushed SHA, or says nothing changed.
4. **Start a new round on the new head.** The loop ends when a round on the final commit finds nothing critical or important. A round that pushed fixes never counts as the clean round.
5. **Security-sensitive PRs also get one `security-review` pass.** That means anything touching how `GODADDY_PAT` is passed, used or could be printed, the `permissions:` or `environment:` of a job, checkout settings, or how inputs reach the shell. Real findings from it get fixed the same way.
6. **Stop after 8 rounds.** If round 8 still finds important issues, stop and ask Drew, with the open findings.
7. **Bring the final head up to date.** If `main` has moved, merge it into the branch first and re-run the step 1 checks. Never rebase or force-push. If that merge had conflicts, or changed any file the PR touches, run another review round on the merged head before merging.
8. **Squash-merge the PR into `main`.** If GitHub refuses the merge (for example, a required review), stop and ask Drew. Never bypass branch protection without Drew's explicit OK. Then tell Drew the number of rounds, the important fixes in plain words, and any nits left open.

## Stop and ask Drew

- **A security finding whose fix is a judgement call.** Fix it yourself only when the fix is clearly right.
- **A breaking interface change**: renaming or removing an input, secret or output, or changing what a default does. Callers pin by SHA, so it won't break them silently, but it needs a major version.
- **Tags and releases.** Creating, moving or deleting a tag or GitHub release needs Drew's explicit OK.
- **Anything specific to one project or account** (app IDs, host names, internal URLs). This repo is public; keep that out and ask if a fix seems to need it.

## Reporting

- **Progress:** keep the thread checklist current with the round count and the important fixes so far.
- **First real run:** changes to the deploy logic can only be proven by a caller's run. List what to check on the next real deploy (preview upload, publish, outputs) in the final report.
