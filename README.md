# Shared GitHub workflows

Reusable workflows for my Go SDK repos.

## `go-sdk-ci.yml`

Runs gofmt, `go mod tidy -diff`, vet, golangci-lint and govulncheck; race tests on
both the `go.mod` Go version and the latest stable; and linux/amd64 and linux/arm64
builds.

```yaml
jobs:
  ci:
    uses: rmrobinson/.github/.github/workflows/go-sdk-ci.yml@v1
```

| Input | Default | Effect |
|---|---|---|
| `macos` | `false` | Also build and test on macOS |
| `check-generate` | `false` | Fail if `go generate ./...` changes anything |
| `test-count` | `1` | Runs of each test, to catch nondeterminism |

For branch protection, require the single check `ci / Result`.

## `go-sdk-release.yml`

Checks the version against API changes with `gorelease`, reruns CI with its default
inputs, then tags the commit and creates a GitHub release. It only runs from the
default branch.

```yaml
on:
  workflow_dispatch:
    inputs:
      version:
        description: Version to release, such as v0.1.0
        required: true
        type: string

jobs:
  release:
    permissions:
      contents: write
    uses: rmrobinson/.github/.github/workflows/go-sdk-release.yml@v1
    with:
      version: ${{ inputs.version }}
```

## Versioning

Callers use the `v1` tag, which moves forward with compatible changes. A change that
could break callers gets a new major tag.

The golangci-lint and govulncheck versions here are repeated in each SDK's
`Makefile`; update them together.
