# godaddy-nodejs-cicd-actions

Reusable GitHub Actions workflows for GoDaddy's Node.js Hosting platform.

## `reusable-gd-nodejs-deploy.yml`

Deploys a commit of your repository to a Node.js Hosting app through the [GoDaddy Hosting API](https://developer.godaddy.com/en/docs/api-users/hosting/workflows/deploy-nodejs-app). It does what the two buttons in the hosting panel do:

1. **Update preview**: zips the source with `git archive` (tracked files only, so `.env` and `node_modules` never go in) and uploads it to the app's preview environment.
2. **Publish to live**: promotes preview to the live environment.

Each step is polled until it finishes, with retries on rate limits and server errors.

### Before you start

- **Turn off Git sync** for the app in the hosting panel. The platform refuses ZIP uploads while an app is connected to a GitHub repository.
- The app's `package.json` needs `name`, `version`, `main`, `build` and `start`. The platform runs `npm install` and the build itself. The zip must be under 100 MB.
- **Create a Personal Access Token** in your GoDaddy account with these scopes:
  - `hosting.application:read`
  - `hosting.source:read`
  - `hosting.source:write`
  - `hosting.deployment:execute`
- **Create a GitHub environment** in your repository (for example `production`), limit its deployment branches to the branches you deploy from, and add the token to it as a secret named `GODADDY_PAT`. Keeping it in an environment rather than as a repository secret means a workflow run on any other branch can't read it.
- If your account has more than one Node.js app, find the app's ID and pass it as `app-id` (a repository variable works well for this).

### Usage

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      mode:
        type: choice
        options: [preview, publish-preview, preview-and-publish]
        default: preview

permissions:
  contents: read

jobs:
  deploy:
    uses: DrewAPicture/godaddy-nodejs-cicd-actions/.github/workflows/reusable-gd-nodejs-deploy.yml@<full commit SHA> # X.Y.Z
    permissions:
      contents: read
    with:
      environment: production
      app-id: ${{ vars.GODADDY_APP_ID }}
      mode: ${{ github.event_name == 'push' && 'preview-and-publish' || inputs.mode }}
      # On a push, refuse to deploy if main has moved on since (for example,
      # a re-run of an old run).
      require-branch-tip: ${{ github.event_name == 'push' && 'main' || '' }}
    secrets:
      GODADDY_PAT: ${{ secrets.GODADDY_PAT }}
```

Pass the secret **by name** as shown, not with `secrets: inherit`, so the workflow gets only the token and none of your other secrets. You can pass it by name even though it lives only in the environment: the job runs in that environment, so the environment's value is used. A calling job can't set `environment:` itself; use the `environment` input instead.

### Modes

| Mode | What it does |
| --- | --- |
| `preview` | Uploads the source to preview and stops. Check the preview, then run `publish-preview`. |
| `publish-preview` | Publishes what is already in preview, with no upload, so the build you checked is the one that goes live. |
| `preview-and-publish` | Uploads, then publishes. The default. |

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `mode` | `preview-and-publish` | See [Modes](#modes). |
| `environment` | `production` | GitHub environment the job runs in. It should hold `GODADDY_PAT`. |
| `app-id` | empty | Hosting app ID. When empty, the account's only Node.js app is used; with several apps the run fails and lists them. |
| `ref` | the triggering commit | Commit SHA or branch of your repository to deploy. |
| `require-branch-tip` | empty | Branch name. When set, the deploy stops unless the checked-out commit is still that branch's tip. |
| `working-dir` | `.` | Folder to deploy, relative to the repository root, for apps that aren't at the root. |
| `exclude-paths` | `.github .claude` | Space-separated paths, relative to `working-dir`, left out of the zip. |
| `timeout` | `40` | Job timeout, in minutes. |
| `concurrency-group` | per repository and `app-id` | Concurrency group for the deploy job. See [Concurrency](#concurrency). |

### Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GODADDY_PAT` | yes | The Personal Access Token above. The run fails up front if it's empty. |

### Outputs

| Output | Description |
| --- | --- |
| `app-id` | The app that was deployed to. |
| `deployed-sha` | The commit uploaded to preview. Empty in `publish-preview` mode. |
| `import-id` | ID of the preview upload. Empty in `publish-preview` mode. |
| `deployment-id` | ID of the publish to live. Empty in `preview` mode. |
| `published` | `true` when preview was published to live. |

### Concurrency

The deploy job sets its own concurrency group, so two deploys to the same app queue instead of racing to upload to preview. In-progress runs are never cancelled. The default group is built from the repository and the `app-id` input as written (empty counts as its own value), so different apps don't block each other. It doesn't depend on the environment, so two environments that deploy to the same app still share it. It can't see that two different values point at the same app: if one workflow leaves `app-id` empty and another sets it, give them both the same `concurrency-group`. GitHub concurrency groups only apply within one repository, so deploys from two different repositories to the same app can't be serialized this way, even with the same `concurrency-group`. Deploy each app from one repository.

Set `concurrency-group` to share one lock with other workflows (for example, a database migration job). Don't also give the calling job a concurrency group with the same name, or the two will block each other.

### Versioning

Releases are exact semver tags with no `v` prefix (`1.0.0`, `1.1.0`, ...). There is no moving major tag. Pin the workflow to the **full commit SHA** of a release tag, with the tag in a comment, as in the usage example. A pinned SHA can't change under you, and Dependabot's `github-actions` updates can propose new releases.

## License

[MIT](LICENSE)
