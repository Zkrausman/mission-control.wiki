# Data model and architecture

Mission Control presents observations that an operator explicitly supplies. It does not discover repositories or independently verify the reported work.

```mermaid
flowchart LR
  A[Owner-exported JSON] --> B[Validate and combine]
  B --> C[Loopback Go server]
  C --> D[Embedded read-only dashboard]
  E[Optional public GitHub importer] --> F[JSON written by operator]
  F --> B
  G[Optional aggregate local inputs] --> C
```

## Main snapshot

The main input contains projects and related evidence, review, task, milestone, decision, and pull-request observations. Every observation retains explicit status, provenance, and timestamps where provided. A project may supply its current head SHA, and a check may supply the SHA it observed; the dashboard shows the reported outcome separately from whether it matches that supplied head.

Unknown values remain unknown. A missing timestamp does not imply an empty or current observation, and an old passing result does not establish the current head as passing. The dashboard's freshness labels describe the supplied timestamps; they do not certify whether an upstream check remains valid.

Milestone prerequisites are shown only when explicitly declared. Tasks, histories, approvals, and decisions are display-only observations: Mission Control does not infer them or submit actions.

## Optional inputs

- `github-snapshot` makes bounded unauthenticated read requests for public metadata from repositories named on the command line. It emits JSON; the operator decides whether to save and supply that output.
- `--system-metrics` opts in to aggregate local operating-system pressure readings. It does not inspect individual processes or write readings into project snapshots.
- `--knowledge-usage FILE` reads one explicitly supplied aggregate file. See the [knowledge-usage contract](https://github.com/Zkrausman/mission-control/blob/master/docs/knowledge-usage.md).
- `--delivery-evidence FILE` exposes an optional aggregate through a fixed read-only API on Linux. It has no dashboard panel. See the [delivery-evidence contract](https://github.com/Zkrausman/mission-control/blob/master/docs/delivery-evidence.md).
- Managed Linux state can include a cooperative coordination ledger. The ledger records manual observations; it does not launch or schedule work. See [resource coordination](https://github.com/Zkrausman/mission-control/blob/master/docs/resource-coordination.md).

These features have separate input paths and are disabled unless selected. See [Privacy and security](Privacy-and-Security) before using real local data.
