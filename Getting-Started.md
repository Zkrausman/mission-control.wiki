# Getting started

## Requirements

- Go 1.26 or newer
- A checkout of the Mission Control repository

Mission Control has no required external Go modules. The quickstart uses the repository's explicitly synthetic fixture.

## Run the synthetic example

From the repository root, validate the fixture and start the local dashboard:

```sh
go run ./cmd/mission-control validate --snapshot fixtures/demo.json
go run ./cmd/mission-control serve --snapshot fixtures/demo.json
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080). The default server binds to loopback and reads the fixture at startup.

## Load an exported snapshot

Export a sanitized JSON snapshot with generic project and record details, then pass its path explicitly:

```sh
go run ./cmd/mission-control validate --snapshot ./delivery-snapshot.json
go run ./cmd/mission-control serve --snapshot ./delivery-snapshot.json
```

Each snapshot file is limited to 1 MiB; up to five explicit files can be combined. Validation rejects malformed or ambiguous data. Do not include credentials, private paths, raw conversations, or sensitive project details. See [Data model and architecture](Data-Model-and-Architecture) and the [repository documentation map](https://github.com/Zkrausman/mission-control/blob/master/docs/index.md).

To import bounded metadata from a public GitHub repository, run the optional command yourself and save its output explicitly:

```sh
go run ./cmd/mission-control github-snapshot --repository OWNER/NAME > github-snapshot.json
go run ./cmd/mission-control validate --snapshot github-snapshot.json
go run ./cmd/mission-control serve --snapshot github-snapshot.json
```

This importer is unauthenticated and read-only. It accepts only repositories you name; the dashboard itself does not contact GitHub.

## Refresh behavior

The dashboard refresh request rereads the configured files. If a replacement is invalid or unavailable, the last validated snapshot remains visible and is marked stale. Direct `serve` mode does not rewrite its input files; managed local mode has an explicit validated replace and rollback workflow. For the complete contract, use the [repository guides](https://github.com/Zkrausman/mission-control/tree/master/docs).
