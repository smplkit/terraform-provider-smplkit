# Contributing

Thank you for your interest in contributing to smplkit. This guide covers this repository; the
organization-wide policies live in [smplkit/.github](https://github.com/smplkit/.github/blob/main/CONTRIBUTING.md).

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- Security problems: do not open an issue. Follow [SECURITY.md](https://github.com/smplkit/.github/blob/main/SECURITY.md).
- Everyone participating is expected to follow the [Code of Conduct](https://github.com/smplkit/.github/blob/main/CODE_OF_CONDUCT.md).

## Contributor License Agreement

Contributions require signing the smplkit Individual Contributor License Agreement
([CLA.md](https://github.com/smplkit/.github/blob/main/CLA.md), also published at https://gist.github.com/notmikegorman/baeb7455920b6878dcd50b3d0c469145). When you open your first pull request, the
CLA Assistant bot comments with a link. Sign once and it covers every smplkit repository. We can't
merge a pull request until the CLA is signed.

## Building and testing

Requirements: Go (see `go.mod`), [golangci-lint](https://golangci-lint.run/) and Terraform for acceptance tests.

```bash
make build         # produces terraform-provider-smplkit
make test          # unit tests
make vet           # go vet
make lint          # golangci-lint
make docs          # regenerate docs/ with tfplugindocs
make docs-check    # fail if committed docs differ from generated
```

Acceptance tests (`make testacc`, `TF_ACC=1`) run against a live smplkit server and are destructive;
point them only at a throwaway account. HCL files under `examples/` feed the generated registry docs,
so they don't carry SPDX headers.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`. Release versions are derived from commit messages, so the prefix matters.

## Pull requests

- Keep each pull request focused on one change.
- Add or update tests for any behavior you change.
- Make sure lint and tests pass locally before you push.
- New source files start with an SPDX license header for this repository's license
  (`MPL-2.0`), for example `// SPDX-License-Identifier: MPL-2.0`.
