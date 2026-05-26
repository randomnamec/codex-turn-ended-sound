---
name: codex-turn-ended-sound
description: Use when the user wants Codex to play a sound or notification after each assistant turn, configure the global Codex notify hook, install the same hook on SSH-connected remote servers, or debug Codex config errors such as notify being placed under [features].
---

# Codex Turn-Ended Sound

Use this skill to install, sync, or debug a Codex `notify` hook that fires when an assistant turn completes.

## Core Workflow

1. Inspect the active Codex config:

   ```bash
   grep -n '^notify\|^\[features\]' ~/.codex/config.toml
   ```

2. Install locally:

   ```bash
   scripts/install-codex-turn-ended-sound --local
   ```

3. Install on SSH hosts:

   ```bash
   scripts/install-codex-turn-ended-sound PI server-alias
   ```

4. Verify:

   ```bash
   ~/.codex/bin/codex-turn-ended-sound --test
   tail -20 ~/.codex/log/codex-turn-ended-sound.log
   ```

   For remote hosts:

   ```bash
   ssh PI 'grep -n "^notify\|^\[features\]" ~/.codex/config.toml; tail -20 ~/.codex/log/codex-turn-ended-sound.log'
   ```

## Important Rules

- `notify = [...]` must be a top-level TOML key, before the first table header such as `[projects...]`, `[plugins...]`, or `[features]`.
- Never append `notify` to the end of `config.toml` blindly. If the file ends inside `[features]`, Codex will parse it as `features.notify` and may fail with `invalid type: sequence, expected a boolean`.
- Existing Codex sessions may need to be restarted to read the updated config.
- On macOS, the hook plays with `afplay` or `osascript`. On Linux, it tries `paplay`, `aplay`, `canberra-gtk-play`, `notify-send`, then terminal bell.
- Remote server sound plays on the remote environment. If Codex Desktop is only editing a remote workspace while the agent still runs locally, the local hook is the one that matters.

## Included Scripts

- `scripts/install-codex-turn-ended-sound`: installs the hook locally or to SSH hosts and places `notify` at the top level.
- `scripts/codex-turn-ended-sound-portable`: portable hook for macOS and Linux.

## Troubleshooting

If Codex fails to start with a configuration error, read `references/troubleshooting.md` and inspect the line numbers around `[features]`.
