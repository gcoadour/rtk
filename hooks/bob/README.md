# IBM Bob Shell Hooks

> Part of [`hooks/`](../README.md) — see also [`src/hooks/`](../../src/hooks/README.md) for installation code

## Specifics

- Uses the `rtk hook bob` Rust binary (not a shell script) -- no `jq` dependency
- `SessionStart` hook declared under the `hooks` key of Bob's `settings.json`
- Reads Bob's stdin JSON payload (`event`, `session_id`) and emits [`rules.md`](rules.md) on stdout,
  which Bob injects into the model context for the session
- Non-`SessionStart` event / malformed JSON / empty stdin → silent no-op (exit 0, empty stdout)
- Installed with `rtk init --agent bob` (project) or `rtk init -g --agent bob` (global)

## Why this is guidance, not transparent rewrite

Bob Shell hooks **cannot rewrite tool input**. Its lifecycle-hooks documentation lists
"Input rewriting" under current limitations: hooks cannot modify the prompt or the tool input
before it reaches the model. `PreToolUse` ignores stdout entirely — the only lever is exit code
`2`, which blocks the tool outright.

That rules out the transparent-rewrite mechanism RTK uses for Claude Code, Cursor, Gemini,
Copilot, Droid and Vibe (`updatedInput` / `hookSpecificOutput.tool_input` / `updated_input`).
RTK deliberately does **not** install a blocking `PreToolUse` hook: the suggested replacement
command could only travel over stderr, which Bob writes to its own logs without surfacing it to
the model, so blocking would strand the agent with no actionable reason. RTK hooks never block.

`SessionStart` is the one channel whose stdout reaches the model, so that is what RTK uses. This
places Bob Shell in the "rules file" integration tier: the agent is told to prefer `rtk <cmd>`,
but compliance depends on the model following the instruction.

## Trusted folders

Bob only loads a workspace `.bob/settings.json` in a trusted folder; in an untrusted folder the
file is ignored silently and the project-scoped hook never runs. The global
`~/.bob/settings/settings.json` is unaffected by folder trust, so `rtk init -g --agent bob` is the
installation whose execution is unconditional.

## Notes

- This directory holds no deployed artifact — the hook is a subcommand of the RTK binary
  (`rtk hook bob`), not a standalone script or plugin file. `rules.md` is compiled into the binary
  with `include_str!` and written to stdout at runtime, never installed to disk.
- Bob Shell hook contract reference: https://bob.ibm.com/docs/shell/configuration/lifecycle-hooks
