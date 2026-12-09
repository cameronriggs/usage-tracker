# Usage Tracker notes

## 2026-12-09: v1.5 renews an expired Claude login (committed, not released)

- Problem: "Login expired" overnight. Cameron mostly uses the Claude desktop
  app now; its chat has its own login. Only Claude Code sessions renew
  `~/.claude/.credentials.json`, and the access token lasts 8 hours.
- Cameron picked "the widget renews it itself" over a read-only "paused"
  state. `ClaudeLogin` does it the way Claude Code does: POST
  `platform.claude.com/v1/oauth/token` with Claude Code's client id, under
  Claude Code's lock folders, re-read under the lock, atomic save.
  `"renewLogin": false` turns it off.
- Tested: lock wait, give-up and stale takeover on a scratch copy; one real
  renewal (new token pair, 8 h expiry, every other field and all 13 MCP logins
  kept, no locks or temp file left); restarted widget read usage fine after.
- The running widget at `D:\Testing\Usage Tracker\UsageTracker.exe` is 1.5.
- Next: Cameron's OK to push and release v1.5.0, then update the work PC.

## 2026-11-25: per-model weekly bars (Fable), v1.4 (released)

- Added a row for each per-model weekly limit Anthropic reports, e.g. "Fable".
- Source: the usage endpoint's `limits[]` array, entries with
  `kind: "weekly_scoped"`, `scope.model.display_name`, `percent` (0-100) and
  `resets_at`. Found by reading Claude Code's own `/usage` code in
  `~/.local/bin/claude.exe`; a direct test call to the endpoint was blocked by
  the permission classifier, so the live shape is not seen yet.
- `Limit.Model` marks a single-model limit. `Limit.Order` sorts all-model
  limits first; `usageFile` still writes only the all-model windows.
- Taskbar strip now adds a column when a provider has 3+ limits (it used to
  drop everything past 2 rows).
- Committed, pushed and released as v1.4.0. If the Fable row never shows with
  real data, check the live reply's shape (the parser is `AddModels`).
