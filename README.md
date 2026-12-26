# terraform-provider-smplkit

The official Terraform provider for [smplkit](https://github.com/smplkit), an open-source, self-hosted suite of application infrastructure: **Config**, **Flags**, **Logging**, **Audit** and **Jobs**, with Postgres as the only dependency. It works against a smplkit server that you run yourself; self-hosting docs are coming soon.
configurations, feature flags, audit forwarders, log groups, environments,
services, and scheduled jobs with Terraform.

The provider is a thin wrapper over the public [Go SDK](https://github.com/smplkit/go-sdk)'s
**management client** — pure CRUD over the documented public API, no
auto-registration side-effects, no hand-rolled HTTP, no internal packages.
See [ADR-052](https://github.com/smplkit/smplkit/blob/main/docs/adrs/ADR-052-terraform.md)
for the design.

## Quick start

```hcl
terraform {
  required_providers {
    smplkit = {
      source  = "smplkit/smplkit"
      version = "~> 1.0"
    }
  }
}

provider "smplkit" {
  # api_key reads from SMPLKIT_API_KEY by default — create one in the
  # smplkit console (Settings → API keys).
}

resource "smplkit_flag" "dark_mode" {
  id      = "dark_mode"
  name    = "Dark Mode"
  type    = "BOOLEAN"
  default = jsonencode(false)
}
```

Full docs are published on the Terraform Registry; see [`docs/`](docs/) for
the source.

## Repository layout

| Path | What it holds |
|------|---------------|
| `internal/provider/` | All resources, data sources, schemas, and SDK glue. |
| `examples/` | Per-resource and per-data-source HCL examples used by `tfplugindocs`. |
| `templates/` | `tfplugindocs` templates (currently just the provider overview page). |
| `docs/` | Generated docs the Terraform Registry ingests — kept in sync via CI. |
| `.github/workflows/` | `ci.yml` (build/lint/test/docs check), `release.yml` (semantic-release + GoReleaser). |

## Development

### Build and unit test

```bash
make build         # produces terraform-provider-smplkit
make test          # unit tests
make vet           # go vet
make docs          # regenerate docs/
make docs-check    # fail if committed docs differ from generated
```

### Acceptance tests

The acceptance suite (`TF_ACC=1`) runs against a live smplkit platform.

It is **destructive** — it deletes the authenticating account's seeded
`development` environment to free a managed slot (ADR-051) — so locally it
must run as a dedicated, isolated throwaway account, never your dev/preview
account (ADR-052 §2.8).

```bash
# Local development against the local platform (ADR-042). Requires the
# product services + Caddy + the app service running — see
# ~/projects/internal/platform/ for the orchestration.
#
# Provision the dedicated, isolated local-acceptance account once:
python3 ~/projects/internal/platform/seed-acceptance-account.py
#
# Then run against it. testacc-local reads the [local-acceptance] profile
# from ~/.smplkit and sets SMPLKIT_API_URL + SMPLKIT_ACC_DESTRUCTIVE=1.
make testacc-local
```

`make testacc` runs the same suite against any smplkit server and requires an
explicit `SMPLKIT_API_URL`.

The tests cover create/read/update/delete, `terraform import`, and drift
for each resource. Header values on `smplkit_audit_forwarder` are
deliberately excluded from `ImportStateVerify` because the audit service
encrypts them at rest and reads return `<redacted>`.


## Publishing

`release.yml` runs on every push to `main`:

1. `semantic-release --dry-run` computes the next version from conventional
   commits.
2. The workflow tags `v$version` directly (semantic-release's own GitHub
   plugin is bypassed — GoReleaser owns the release artifact).
3. GoReleaser builds the platform matrix, signs `SHA256SUMS` with the GPG
   key in `GPG_SIGNING_KEY` / `GPG_SIGNING_PASSWORD`, and creates a GitHub
   release with `terraform-registry-manifest.json` attached. The
   Terraform Registry auto-ingests it.

`GPG_SIGNING_KEY` may be either armored ASCII or base64-encoded armored
ASCII; the release workflow detects the format and decodes if needed
(see `.github/workflows/release.yml`).

## Commit conventions

We use [Conventional Commits](https://www.conventionalcommits.org/); releases are cut from
commit messages. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The Terraform provider is licensed under the [Mozilla Public License 2.0](LICENSE) (MPL-2.0), the license of the HashiCorp provider scaffold it started from. The smplkit servers and console are licensed under AGPL-3.0; the SDKs and tools are MIT, so you can use them in applications under any license.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Contributors sign a CLA the first time they open a pull request. Please report security issues privately, as described in [SECURITY.md](https://github.com/smplkit/.github/blob/main/SECURITY.md).
