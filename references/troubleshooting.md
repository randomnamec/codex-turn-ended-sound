# Troubleshooting

## `invalid type: sequence, expected a boolean in features`

This means `notify = [...]` was parsed as a key inside the `[features]` table:

```toml
[features]
plugin_hooks = true
notify = ["/home/user/.codex/bin/codex-turn-ended-sound", "turn-ended"]
```

Fix it by moving `notify` above the first table header:

```toml
model = "gpt-5.5"
notify = ["/home/user/.codex/bin/codex-turn-ended-sound", "turn-ended"]

[features]
plugin_hooks = true
```

The bundled installer does this automatically by removing every existing `notify` line and reinserting one before the first TOML table.

## Hook does not play

Check whether Codex invoked the hook:

```bash
tail -20 ~/.codex/log/codex-turn-ended-sound.log
```

- If there is no new `invoked` line, restart the Codex session so it reloads `~/.codex/config.toml`.
- If there is an `invoked` line but no sound, run `~/.codex/bin/codex-turn-ended-sound --test` and check the selected player.
- On Linux servers without desktop audio, the hook may only log, send a desktop notification, or emit a terminal bell.

## Verify placement

```bash
nl -ba ~/.codex/config.toml | sed -n '1,120p'
```

`notify` should appear before any `[section]`.
