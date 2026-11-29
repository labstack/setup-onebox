# setup-onebox

Install the [Onebox](https://onebox.run) CLI, `ob`, in a GitHub Actions job.

```yaml
- uses: labstack/setup-onebox@3bb5a910fd3d29bba49c9c6cff0fb9d769951d35 # v2026.11.0
  with:
    version: 2026.11.4-alpha # default: latest
- run: ob deploy --env production --yes
```

Releases use CalVer tags (`vYYYY.M.N`), like Onebox itself. Pin the commit
SHA with the tag as a comment, as above, so Dependabot or Renovate can update
it; `@v2026.11.0` also works. There is no moving major tag.

The action downloads the release archive for the runner's OS and architecture
from [labstack/onebox releases](https://github.com/labstack/onebox/releases),
checks it against the release's `onebox_<version>_checksums.txt`, and puts `ob`
on `PATH`. It runs on Linux, macOS and Windows, on x64 and ARM64.

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | Release to install, with or without the leading `v`. `latest` is the newest published release, alpha included. Pin a version for repeatable deploys. |
| `token` | `${{ github.token }}` | Token used to read the release. |

| Output | Description |
| --- | --- |
| `version` | The installed release, without its leading `v`. |
| `path` | Absolute path of the installed `ob`. |

Deploying from Actions, approval with GitHub environment reviewers, and
keeping server keys on a self-hosted runner are covered in
[Deploy from GitHub Actions](https://onebox.run/docs/guides/deploy-from-github-actions).

## Licence

Apache-2.0
