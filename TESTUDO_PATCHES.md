# Testudo patch ledger

Purpose. Testudo (VISION V2) runs on a stock upstream GeoLibre release plus
at most about 10 core patches. Each patch is either proposed upstream or
justified here as not proposable. Everything else is a plugin that uses the
public plugin and assistant APIs only (`docs/plugin-api.md`).

Base: upstream tag `v3.11.0` (commit 147c52ba), branch `testudo/v3.11`.

## Rules

1. The base is an upstream release tag, never `main` and never the legacy fork history.
2. Rebase onto each new upstream release; update this ledger in the same PR.
3. One row per edited upstream file group. An edit to an upstream file with no row is a defect.
4. Plugins use public APIs only. A needed core change becomes a ledger row (`planned`), not a deep import.
5. Fork PRs target `testudo/v3.11`, never `main`. Nothing is sent to `opengeos/GeoLibre` by an agent; upstream PRs are opened by the owner.
6. No Testudo embed bridge and no `layout=testudo` mode (owner decision: no bridge to the legacy shell).

Status values: `planned`, `applied`, `upstreamed`, `dropped`.

## Patches

| id | patch | upstream files touched | reason | status | upstream PR / not proposed |
|---|---|---|---|---|---|
| P1 | `PluginManager.openWithParams` and `handleUrlParameters` may return a boolean | `packages/plugins/src/plugin-manager.ts`, `packages/plugins/src/types.ts` | Opening one plugin needs an honest success or failure result; absent in v3.11.0 | planned | not yet proposed: to be opened upstream by the owner |
| P2 | `comparisonMapPresentation` store slice and type, used by the secondary map pane (alternative: plugin-side DOM overlay, which would drop this row) | `packages/core/src/store.ts`, `packages/core/src/types.ts`, `apps/geolibre-desktop/src/components/layout/MapGrid.tsx` | Plugin-owned scenario comparison must label the secondary pane; absent in v3.11.0 | planned | not yet proposed: decide overlay vs patch first |
| P3 | Build config: DuckDB parquet extension assets, vite config, i18n `en.json` strings | `apps/geolibre-desktop/vite.config.ts`, `apps/geolibre-desktop/public/` (DuckDB wasm extensions), `apps/geolibre-desktop/src/i18n/locales/en.json`, workspace config if needed | Offline DuckDB with parquet and the strings the plugins need | planned | not proposed: deployment-specific assets; strings may be proposed separately |

## Excluded by decision

Testudo embed bridge (embed protocol, `testudo.ts`, host messaging, theme postMessage, challenge-bound guest protocol) and `layout=testudo` host-controlled panels. Not carried over from the legacy fork.
