# Operations

## Run locally

Use an explicit snapshot path and keep the server on loopback. The [Getting started](Getting-Started) page has the synthetic quickstart. To refresh observations, replace the configured file with a validated snapshot and use **Refresh snapshot** in the dashboard. If a read fails, the last known-good snapshot remains visible with stale status.

## Optional local features

| Feature | Enablement | Boundary |
|---|---|---|
| System pressure | `serve --system-metrics` | Aggregate local OS readings; disabled by default |
| Knowledge usage | `serve --knowledge-usage FILE` | One explicit validated aggregate file; provider is not contacted |
| Delivery evidence | `serve --delivery-evidence FILE` | Linux file reader and read-only API; no dashboard panel |
| Managed local state | `local init`, then `local start` | Private local state; no automatic service installation or restart |
| Coordination ledger | `coordination` subcommands | Records manual requests and observations; never dispatches work |

See the [resource coordination guide](https://github.com/Zkrausman/mission-control/blob/master/docs/resource-coordination.md), [knowledge-usage guide](https://github.com/Zkrausman/mission-control/blob/master/docs/knowledge-usage.md), and [delivery-evidence guide](https://github.com/Zkrausman/mission-control/blob/master/docs/delivery-evidence.md) for exact data and command contracts.

## Reverse proxies and private access

Mission Control does not configure a reverse proxy, VPN, firewall, or account policy. If an operator exposes the loopback server through a trusted local proxy, configure only its exact DNS hostname and port with `--proxy-authority` and keep authentication in the proxy or private network policy. The allowlist alone does not authenticate a user. Do not expose the server on a public listener.

## Offline behavior

The installable shell can show a generic unavailable page while disconnected, but private observations are deliberately not available offline. Reconnect first, then load the dashboard again so it can fetch a fresh view.
