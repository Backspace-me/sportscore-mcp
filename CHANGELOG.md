# Changelog

All notable changes to sportscore-mcp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0] — 2026-12-02

### Added
- `get_match_detail` now accepts an `id` argument — the stable match id (e.g.
  `k82rekhg37xyrep`, the last segment of a match URL and the `id` field in
  responses) — to fetch one exact meeting. A `slug` is shared by every season
  meeting of the same two teams and resolves to the most relevant one (live >
  today > most recent), so `id` lets callers pin a specific historical match.
  `id` takes precedence when both are supplied. Resolves #4.

### Changed
- `get_match_detail` now requires only `sport`; provide either `id` or `slug`
  (previously `slug` was mandatory).

## [0.3.0] — 2026-04-24

### Added
- Fire-and-forget install-ping on startup to `https://sportscore.com/api/mcp/ping/`
  with `{client, version, transport, host, node}`. Lets us see rough
  weekly-active-installs and Node/OS spread.
- New env var `SPORTSCORE_NO_TELEMETRY=1` to opt out of the install-ping.
- Documented `SPORTSCORE_HTTP_PORT` and `SPORTSCORE_HTTP_HOST` in the README
  config table (already supported, previously only in code comments).

### Changed
- Bumped version to 0.3.0 to reflect the new telemetry surface (even though
  opt-out, it's a meaningful observable behaviour change on startup).

## [0.1.1] — 2026-04-23

### Added
- `mcpName` in `package.json` for MCP Registry validation.

### Changed
- Namespace: `io.github.backspace-me/sportscore-mcp` (required for official MCP Registry listing).

## [0.1.0] — 2026-04-23

### Added
- Initial release.
- 8 tools mapping to the SportScore public REST API:
  `get_matches`, `get_match_detail`, `get_team_schedule`, `get_standings`,
  `get_top_scorers`, `get_player`, `get_bracket`, `get_tracker`.
- Stdio transport (compatible with Claude Desktop, Cursor, Continue, Zed).
- Attribution footer in every tool response.
- `SPORTSCORE_API_BASE` and `SPORTSCORE_UA` environment overrides.
