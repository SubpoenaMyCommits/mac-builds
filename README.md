# mac-builds

macOS builds for NOTORYX apps whose source lives in private GitLab projects. Each workflow
clones its project from GitLab with the `GITLAB_TOKEN` secret, builds on GitHub's
macOS runners, keeps the zip as a workflow artifact, uploads it to the GitLab releases project's package registry (as build-N), and, when a release tag is
given, uploads it to that GitLab release.

| Workflow | Builds |
|---|---|
| `core.yml` | NOTORYX Core (universal, ad hoc signed) |
| `ham.yml` | NOTORYX Core Ham (universal, ad hoc signed) |
| `pro.yml` | NOTORYX PRO |
| `independent.yml` | NOTORYX Independent |
| `ops.yml` | NOTORYX Ops |
| `forge.yml` | NOTORYX Forge (.dmg and .app) |

## Secrets

- `GITLAB_TOKEN` (required): GitLab personal access token with `read_repository` and `api`.
- `GIPHY_API_KEY` (optional): Core and Ham GIF search.
- Forge only, optional: `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`.

## Run

Actions tab, pick the app, Run workflow. `ref` empty builds the default branch;
`tag` empty builds without uploading. Or:

    gh workflow run core.yml -R SubpoenaMyCommits/mac-builds -f tag=v10.1.0-rc.36
