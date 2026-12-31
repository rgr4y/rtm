# Progress

## 2026-12-30: 0.0.3 dependency update

- **Outcome:** `npm audit` reports 0 vulnerabilities, and `npm audit fix` no longer loops. `@hono/node-server` 1.x to 2.2.0, `better-sqlite3` to 13, `@types/node` to 26, `engines.node` set to `>=22.12.0`.
- **Root cause:** npm alternated between `@hono/node-server` 1.19.9 (flagged by advisories covering `<=1.19.17`) and 1.19.20 (flagged by GHSA-rmxm-3fg6-px4f, 1.19.10 to 2.1.2).
- **Verification:** build passes; `rtm serve` smoke-tested against an empty DB (`/health`, list, search, batch, errors). Not tested against a populated DB; no test suite.
- **Follow-up:** `hono` stays on 4.x until `@modelcontextprotocol/sdk` accepts 5.
