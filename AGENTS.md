# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-smtp`, a scafctl provider plugin exposing the `smtp` provider for sending email notifications over SMTP with optional STARTTLS encryption and authentication.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-smtp (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name smtp --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-smtp$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml --dry-run
~~~

## Package Layout

- `cmd/scafctl-plugin-smtp/main.go`: Plugin entrypoint calling `sdkplugin.Serve(&smtp.Plugin{})`.
- `internal/smtp/provider.go`: `smtp.Plugin` implementation of `ProviderPlugin`, input/output schemas, `DescribeWhatIf`, SMTP header sanitization, STARTTLS/auth, and exponential-backoff retries.
- `internal/smtp/provider_test.go`: Unit tests and benchmarks for `smtp.Plugin`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal valid example solution exercising the `smtp` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.
- `.github/workflows/benchmark.yaml`: Pull-request `Benchmark Comparison` workflow.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"smtp"`), `CapabilityAction`, `WriteOperations` (`"send"`), and `OutputSchemas` (`CapabilityAction`).
- **Header safety and secret redaction**: Validate header fields (`from`, `to`, `cc`, `bcc`, `subject`) against CR/LF injection (`containsCRLF`), mark `password` in `SensitiveFields` and `WithWriteOnly()`, enforce `tls.VersionTLS12` minimum on `StartTLS`, and keep `DescribeWhatIf` side-effect-free with zero credential output.
- **Context cancellation**: Retry backoff in `sendMail` must honor `ctx.Done()` and close client/writer handles cleanly on error paths.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
