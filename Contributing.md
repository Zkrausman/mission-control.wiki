# Contributing

Mission Control is public, pre-release software. Changes should keep the product read-only, local-first, and explicit about where each observation came from.

## Code map

- `cmd/mission-control/` — CLI commands, server setup, and local managed operations.
- `internal/dashboard/` — snapshot validation, API views, and embedded dashboard assets.
- `internal/githubmeta/` — optional unauthenticated public GitHub metadata importer.
- `internal/localmetrics/`, `internal/knowledgeusage/`, `internal/deliveryevidence/`, `internal/coordination/` — isolated optional local inputs and records.
- `docs/` — canonical local feature guides and contracts; `fixtures/` — synthetic examples.
- `frontend/` — isolated React migration preview, not the installed dashboard.

## Change guidelines

1. Keep observations separate from actions. Do not add implicit repository discovery, account access, command execution, approval, dispatch, or background collection.
2. Preserve unknown, unavailable, stale, and measured-zero as distinct states. Keep provenance and timestamps with displayed observations.
3. Use synthetic fixtures in tests and documentation. Never commit private snapshots, credentials, personal data, or live operational logs.
4. Update the canonical feature guide when a data contract or boundary changes. Keep the root README short and update the documentation map when adding a guide.
5. Keep the React preview isolated unless a separately reviewed integration explicitly changes that boundary.

## Review and checks

Open a pull request with the affected behavior, input contract, and privacy boundary described. The repository's Go workflow runs race-enabled Go tests, build and vet, JavaScript tests, and a Linux local-deployment smoke check. Frontend preview checks are defined separately in the repository. Use the checks that match the changed area and review the hosted results before describing a change as accepted.

For feature status and canonical guides, start at the [repository documentation map](https://github.com/Zkrausman/mission-control/blob/master/docs/index.md).
