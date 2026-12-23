# Changelog

## 0.2.2 – 2026-12-23

- Supports `openai-agents` 0.28 and 0.29 (`>=0.25.0,<0.30`). 0.28 removed an internal helper
  that this package imported, so the package failed to import with it.

## 0.2.1 – 2026-12-11

- Supports `openai-agents` 0.27 (`>=0.25.0,<0.28`); offline and live tests pass with 0.25.0,
  0.26.2 and 0.27.0.
- Allows every `wbxsandbox` 0.x from 0.15.7 (`>=0.15.7,<1`), so a new SDK release no longer
  conflicts with this package. Tested with `wbxsandbox` 0.21.0 and 0.24.0.

## 0.2.0 – 2026-12-01

- Supports `openai-agents` 0.26 (`>=0.25.0,<0.27`); tested with 0.25.0 and 0.26.1.
- Allows `wbxsandbox` up to 0.21 (`>=0.15.7,<0.22`).
- Docs: running programs now continue after a sleeping sandbox wakes up (files are always kept).
- CI: offline tests on both supported SDK minor versions; a manual workflow runs the
  `csv_chart` example end to end against the live service.

## 0.1.0 – 2026-11-18

First release.

- `WBXSandboxClient`, `WBXSandboxClientOptions`, `WBXSandboxSession`, `WBXSandboxSessionState`
  for OpenAI Agents SDK sandbox agents (`openai-agents` 0.25.x).
- Commands, file reads and writes, workspace snapshots (tar) and restore, resume of saved run
  state, exposed ports as HTTPS URLs with an access token.
- `on_exit="sleep"` keeps the sandbox's files after the run so a later resume continues in the
  same workspace; named sandboxes (`name=`) are reused across runs.
- Network policy per sandbox: no network, allowlist, blocklist, IPv4/IPv6.
- Long-running commands from the shell tool keep running in the VM after `yield_time_ms`; the
  agent polls them with `write_stdin` and can stop them with Ctrl-C.
- Not supported yet: manifest mounts (S3, GCS, …), interactive stdin (no terminal device).
