# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.3.0, 2026-12-16

- Breaking: `FetchDividends1Params.CountryCode` and `FetchDividends1Params.Year` changed from `string` to `[]string`. `FetchDividends1Params` is no longer comparable.
- Breaking: `ErrorResponseSchema.Error` and `ErrorResponseSchema.Message` were removed. Added `ErrorResponseSchema.Detail`, `Instance`, `Reason` and `Title`.
- Breaking: error bodies moved to `application/problem+json` fields. `JSON400`, `JSON401`, `JSON404` and `JSON500` and their `GetJSON*` methods were removed from `CreateTaxVoucherRequestsResponse`, `DownloadFileResponse`, `FetchDividends1Response`, `GetActiveCountryListResponse`, `GetCurrentState1Response` and `GetYearsResponse`, where the spec no longer lists them. The replacements are `ApplicationproblemJSON400`, `ApplicationproblemJSON401` and `ApplicationproblemJSON500` with `GetApplicationproblemJSON*` methods, only for the codes each response has. `DownloadFileResponse` and `GetCurrentState1Response` no longer have a 404 field.
- Added `Application.RequiresOnlineReview`, `Application.SemiElectronic`, `Application.SendEnvelope` and `AddAdditionalAccount.SemiElectronic`.
- Added `AccountIdentifier` to `ChangeAccountHolderDetail` and `Customer`.
- Added `PendingTasksResponse` and `RegistrationTasksResponse` fields `DocumentsMessage`, `FileData` and `FormDetails`, and `GetAccountsTasksParams.GetDocs`.
- Added `TitleCode` constants `TitleCodeADMINISTRATOR`, `TitleCodeAccountant`, `TitleCodeCOMPLIANCECONTACT`, `TitleCodeCOMPLIANCEOFFICER`, `TitleCodeOutsideAuditor` and `TitleCodePolicyTrader`. `TitleCode.Valid` accepts them.

## v0.2.2, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes three standard library vulnerabilities found by govulncheck, including GO-2026-7049 in `net/http`.
- The development image is based on `golang:1.26.12-trixie`, pinned by its new digest. The Go version in the setup reference for the `go-ibkr` skill is updated to match.
- No exported identifiers changed.

## v0.2.1, 2026-12-01

- The generated client sets `HttpOnly` and `Secure` on the `api` cookie it builds in `NewOpenWebsocketRequest`. The cookie is sent through `AddCookie`, which writes only the name and value, so requests are unchanged.
- Added `templates/client.tmpl`, a copy of the oapi-codegen client template with that one change, and registered it in `config.yaml` under `user-templates`. This clears the two blocking semgrep findings. No exported identifiers changed.

## v0.2.0, 2026-11-24

- `ContractRules.TifDefaults.TIF` changed from `*string` to `*ContractRulesTifDefaultsTIF`. New constants cover `DAY`, `EPD`, `ERL`, `GTC`, `IOC`, `OPG` and `PAX`. Callers that assign or read a plain string must convert.
- `IndividualIRABene.Ownership` changed from `*int64` to `*float32`.
- Added `ContractRules.FractionsInTif`.
- Added `IdentityDocument.CardColor` with the `IdentityDocumentCardColor` type and the constants `IdentityDocumentCardColorBLUE`, `IdentityDocumentCardColorGREEN` and `IdentityDocumentCardColorYELLOW`. Added `IdentityDocument.IssuingState`.
- Added `IdentityDocumentDocType` values `IdentityDocumentDocTypeHKANDMACAUENTRYPERMIT`, `IdentityDocumentDocTypeSIN`, `IdentityDocumentDocTypeSSN` and `IdentityDocumentDocTypeTAXID`.
- Added the time in force values `EPD` and `ERL` to `OrderStatusTif` and `SingleOrderSubmissionRequestTif`. Added `EPD`, `ERL` and `PAX` constants for `SubmitModelPortfolioOrderJSONBodyOrdersTif`.

## v0.1.7, 2026-11-19

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` crash GO-2026-6859 found by govulncheck.
- The development image is based on `golang:1.26.11-trixie`, pinned by its new digest. The Go version in the setup reference for the `go-ibkr` skill is updated to match.

## v0.1.6, 2026-11-05

- Development image package installation uses HTTPS and bounded retries for signed snapshot indexes and package downloads.

## v0.1.5, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.4, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The skill's frontmatter is valid YAML again; an unquoted colon in the description stopped it from parsing. The README example matches `example_test.go`.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- Added the `go-ibkr` agent skill. The README's new Agent integrations section has the install commands for Claude Code, Codex and ClawHub.

## v0.1.0, 2026-10-16

- Added `ibkr`, a REST client for the Interactive Brokers Web API generated with oapi-codegen from the published OpenAPI document (spec version 2.41.0, 179 paths).
- `make generate` downloads the current spec and patches its broken path parameters and duplicate operation IDs before generating. The spec is not committed.
