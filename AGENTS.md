# AGENTS.md

Agent-facing context for `godaddy-nodejs-cicd-actions`: reusable GitHub Actions workflows for GoDaddy's Node.js Hosting platform.

## What's here

- `.github/workflows/reusable-gd-nodejs-deploy.yml`: the reusable deploy workflow (`on: workflow_call`). Uploads a zip of the caller's source to an app's preview through the GoDaddy Hosting API, then publishes it to live. The deploy logic is inline bash in its `run:` steps, so a caller's pinned SHA is exactly the code that runs. Don't move it into a separate script file: a called workflow has no documented way to find its own ref, so it couldn't check that file out at the matching version.
- `.github/workflows/lint.yml`: actionlint (with shellcheck over every `run:` block) on PRs and pushes to `main`.
- `README.md`: the public docs for callers (inputs, secrets, outputs, setup). Keep it in step with the workflow's interface.

## Rules

- **This repo is public.** Keep it generic: no app IDs, account details, host names, internal URLs or notes about any particular project's infrastructure, in code, docs, commits, PRs or issues.
- **Every PR goes through the review loop** (`.claude/skills/review-loop/SKILL.md`) until a round comes back clean, then gets squash-merged. Asking for the review loop is also approval to merge.
- **Never write `${{ ... }}` inside a `run:` block**, not even in a comment or an error message: GitHub substitutes it before the shell runs. Pass inputs and secrets in through `env:` and read them as shell variables.
- **Pin third-party actions by full commit SHA** with the version in a comment, as `actions/checkout` is.
- **Interface changes are breaking for callers.** Renaming or removing an input, secret or output, or changing a default's behaviour, needs a major version bump.

## Releasing

Releases are exact semver tags with no `v` prefix (`1.0.0`), each with a GitHub release. There are no moving major tags (`1` or `v1`). Callers pin the full commit SHA of a release tag.
