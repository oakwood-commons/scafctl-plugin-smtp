# scafctl-plugin-smtp

SMTP email provider plugin for scafctl. Sends emails via SMTP with optional STARTTLS
encryption, authentication, and transient-failure retries.

## Names

This plugin uses the following names across different surfaces:

| Surface | Value |
|---------|-------|
| Repository | `scafctl-plugin-smtp` |
| Go module | `github.com/oakwood-commons/scafctl-plugin-smtp` |
| Binary | `scafctl-plugin-smtp` |
| Provider name | `smtp` |
| Catalog artifact | `smtp` |

The **provider name** is what users reference in solutions (`provider: smtp`).
It comes from the RPC contract (`GetProviders` / `GetProviderDescriptor`), not from
the binary filename.

## Installation

~~~bash
# Install from catalog
scafctl plugins install smtp

# Or build from source using actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-smtp
~~~

## Usage

Declare the `smtp` plugin in `bundle.plugins` and reference the **smtp** provider
in workflow actions (see [examples/solution.yaml](examples/solution.yaml) for a
complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: smtp
      kind: provider
      version: ">=0.1.0"

spec:
  workflow:
    actions:
      notify-team:
        provider: smtp
        inputs:
          host: smtp.example.com
          port: "587"
          from: alerts@example.com
          to:
            - oncall@example.com
            - team-lead@example.com
          subject: "Deployment Complete"
          body: "The production deployment finished successfully."
          starttls: true
~~~

### Inputs

| Name | Required | Description |
|------|----------|-------------|
| `host` | yes | SMTP server hostname |
| `port` | no | SMTP port (default: `"587"`) |
| `from` | yes | Sender email address |
| `to` | yes | Recipient email address(es) |
| `subject` | yes | Email subject line |
| `body` | yes | Email body content |
| `contentType` | no | `text/plain` or `text/html` (default: `text/plain`) |
| `cc` | no | CC recipient(s) |
| `bcc` | no | BCC recipient(s) |
| `username` | no | SMTP auth username |
| `password` | no | SMTP auth password (sensitive) |
| `starttls` | no | Enable STARTTLS (default: `true` when `username` is provided) |
| `maxRetries` | no | Maximum retry attempts for transient failures, `0`-`50` (default: `0`) |

### Output

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether the email was sent |
| `recipients` | integer | Total recipients (`to` + `cc` + `bcc`) |
| `data` | object | Additional send details (`attempts`: integer) |

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
scafctl run action test          # Run unit tests with -race
scafctl run action test-cover    # Run tests with atomic coverage
scafctl run action format-check  # Check gofmt -s formatting
scafctl run action lint          # Run golangci-lint
scafctl run action build         # Build dist/scafctl-plugin-smtp
scafctl run action bench         # Run benchmarks
scafctl run action clean         # Remove build and coverage artifacts
scafctl run action ci            # Full local CI pipeline (format-check, lint, test, build)
~~~

## Local Testing

~~~bash
# Build and install as a local catalog artifact
scafctl run action build
scafctl build plugin --force --name smtp --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-smtp$(go env GOEXE)"

# Validate and dry-run the bundled example solution
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml --dry-run
~~~

## Release

Pushing a signed `vX.Y.Z` tag triggers [.github/workflows/release.yaml](.github/workflows/release.yaml), which invokes the shared `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` workflow using the built-in `GITHUB_TOKEN` (no static PAT required): it runs `-race` tests, builds multi-platform GoReleaser archives (`linux`, `darwin`, `windows` across `amd64` and `arm64`) with keyless Cosign checksum signing, publishes and signs the OCI catalog artifact, and refreshes and verifies the catalog index.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
