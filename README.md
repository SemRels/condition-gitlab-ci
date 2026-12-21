# condition-gitlab-ci

[![Latest Release](https://img.shields.io/github/v/release/SemRels/condition-gitlab-ci?label=version&color=blue)](https://github.com/SemRels/condition-gitlab-ci/releases/latest)
[![CI](https://github.com/SemRels/condition-gitlab-ci/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/condition-gitlab-ci/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/condition-gitlab-ci)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/condition-gitlab-ci/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/condition-gitlab-ci)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/condition-gitlab-ci)](https://api.reuse.software/info/github.com/SemRels/condition-gitlab-ci)

Allows releases only when semrel is running inside GitLab CI.

This plugin is distributed as the standalone Go binary
`semrel-plugin-condition-gitlab-ci`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/condition-gitlab-ci
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/condition-gitlab-ci/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/condition-gitlab-ci:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/condition-gitlab-ci:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/condition-gitlab-ci/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/condition-gitlab-ci"
    phase: condition
```

## Options

This plugin has no options. It relies on CI-provided environment state.

## `SEMREL_*` release context used

This plugin does not consume any `SEMREL_*` release context variables directly.

## Example behavior

The plugin checks the CI environment and succeeds when `GITLAB_CI=true`. Outside
GitLab CI it exits non-zero to stop the release.

## GitLab CI component

In addition to the condition plugin binary above, this project ships a
ready-to-use [GitLab CI/CD component](templates/release.yml) that wraps semrel
in a single `release` job:

```yaml
include:
  - remote: 'https://raw.githubusercontent.com/SemRels/condition-gitlab-ci/main/templates/release.yml'
```

Set a masked/protected `SEMREL_TOKEN` CI/CD variable, then push to your default
branch. Supported inputs (`dry_run`, `config`, `stage`, `semrel_version`) are
documented at the top of [`templates/release.yml`](templates/release.yml). Note:
formal listing in the [GitLab CI/CD
Catalog](https://docs.gitlab.com/ee/ci/components/) requires this project to
also exist as a GitLab-hosted project with the Catalog feature enabled — the
`remote:` include above works without that and needs no GitLab account on your
side.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/conditions/condition-gitlab-ci/
