# Changelog

All notable changes to JevLens are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-11-11 · Final sealed release

The project is complete and sealed: the feature set is frozen, the repository
is archived, and no further development is planned. This release finalises the
package for long-term use.

### Changed
- Version 1.0.0 marks the feature set as stable and final.
- The `clean` script is now cross-platform (`node -e` instead of `rm -rf`), so
  `prepublishOnly` also works on Windows.
- The CLI help's MCP registration examples use the published scoped package
  name `@a742987/jevlens` (the unscoped name is not installable from npm).
- README (中文 / English / 日本語) now states the sealed project status.

### Added
- This changelog; it ships with the npm package.

## [0.1.1] — 2026-10-30

### Fixed
- The version string (`jevlens --version`, doctor, panel) recognises the scoped
  package name `@a742987/jevlens` instead of reporting `0.0.0-dev`.

## [0.1.0] — 2026-10-30

First public release, published as `@a742987/jevlens` (npm blocked the unscoped
name as too similar to an existing package).

### Added
- **MCP server (stdio)** with three tools: `jev_ask` (ask Jev, record the full
  exchange), `jev_trace` (read recent decisions back, with label / run id /
  time-range / low-confidence filters and `include_payload`), `jev_export`
  (Markdown / CSV reports, writes confined to the workspace).
- **Append-only JSONL trace store**: one file per day, per-file record cap with
  rotation, torn-line tolerance, incremental aggregate index.
- **Local web panel** (`jevlens ui`): loopback-only, no auth, 3s polling,
  probability bars, confidence alerts with an editable persisted threshold,
  whole-store summary cards, Chart.js confidence charts with a text fallback,
  label / text / flagged filters, deep links, one-click export.
- **Fail-open decision path**: unreachable API, missing answers or unwritable
  storage degrade to an `undecided` result instead of breaking the agent run;
  a watchdog enforces the timeout independently of the SDK.
- **Providers**: TypeSafe Jev (live), self-hosted CLM-8B via `clm-serve`
  (`--provider clm`, `CLM_BASE_URL`, `CLM_API_KEY`), and a deterministic offline
  mock provider; `auto` selection with `--provider` / `JEVLENS_PROVIDER` pinning.
- **Question quality hints**: overlap detection (word + character-bigram Dice,
  English and CJK), option/bucket count checks, duplicate buckets, missing
  instructions — advisory, never blocking.
- **Credential scrubbing at write time**: credential-shaped keys, environment
  secret values and credential-shaped tokens are redacted; oversized strings
  and deep nesting are truncated.
- **CLI**: `mcp`, `ui`, `watch` (low-confidence alerts with desktop
  notifications), `stats` (tokens, latency, undecided rate, per label, `--json`),
  `doctor` (install diagnostics with a non-tracing probe), `inspector`
  (official MCP Inspector), `help`, `--version`.
- Run ids (`JEVLENS_RUN_ID`, per-call `run_id`, MCP session fallback) to group
  the decisions of one agent run; agent `name@version` recorded per decision.
- Configuration precedence: defaults < `.jevlens/config.json` < environment <
  CLI flags; `--base-url` / `--api-key` routed to the selected backend, keys
  never persisted.
- 82 tests on the built-in Node runner, covering storage, config, scrubbing,
  quality heuristics, fail-open paths, exports, the panel HTTP API and a real
  MCP client over stdio; CI on Node 22.18 and 24 against both the TypeScript
  sources and the built CLI.

[1.0.0]: https://github.com/a742987/JevLens/releases/tag/v1.0.0
[0.1.1]: https://github.com/a742987/JevLens/releases/tag/v0.1.1
[0.1.0]: https://github.com/a742987/JevLens/compare/20c86e2...4d7a5fe