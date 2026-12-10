# Privacy and security

Mission Control is designed to display explicitly supplied observations on a local dashboard. Keep input records generic and sanitized; do not put credentials, private project paths, raw conversation text, or sensitive identifiers in snapshots or aggregates.

## Network and authority

- The server defaults to a loopback address and rejects non-loopback listen addresses.
- The dashboard reads the local server. It does not transmit project snapshots to a hosted service.
- `github-snapshot` is a separate, manually invoked command. It makes bounded unauthenticated reads of public metadata from repositories explicitly named by the operator and does not write to GitHub.
- An exact proxy-authority allowlist can support a trusted local reverse proxy. It is a host-authority check, not application authentication; any proxy must have its own access controls.
- Snapshot paths and optional aggregate file paths are local command-line configuration. HTTP requests cannot select a filesystem path.

## Local data handling

The JSON decoders enforce bounded input and reject malformed or unknown fields, invalid references, duplicate IDs, and invalid values. In direct `serve` mode, snapshot files are read-only inputs. Managed local mode offers an explicit validated replacement workflow for its private active snapshot; it does not rewrite the external file you export from. Optional system metrics are disabled by default and report aggregate machine pressure, not per-process data.

The installable web shell is not an offline data product. Its service worker caches only a generic unavailable page, stylesheet, and icon. It does not cache the dashboard document, API responses, snapshots, or metrics. When the app detects disconnection or a failed data request, it clears the displayed private model and requires a fresh online load after reconnecting.

## Interpretation limits

Mission Control is a view over supplied information. Provenance and freshness labels do not independently verify upstream events. A passed historical check, an old snapshot, low machine pressure, or an empty queue does not authorize a merge, deployment, or heavy job. Owner decisions and coordination records do not execute actions.

See the [input-specific contracts](https://github.com/Zkrausman/mission-control/tree/master/docs) for exact schemas, limits, freshness rules, and operating-system support.
