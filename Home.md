## Weekly experiments

I’m [Sergey Romanov](https://github.com/saromanov). Each week I test what happens to your work when a coding agent edits files or tries to undo a mistake.

| Experiment | What I tested |
| --- | --- |
| [S21 · Two edits, one file](https://github.com/saromanov/unlucky-agent/wiki/S21) | Codex and OpenCode · five live runs each |
| [S20 · If the snapshot is gone, should Undo delete my notes?](https://github.com/saromanov/unlucky-agent/wiki/S20) | OpenCode · Git restore service |
| [S19 · Can a failed Undo change my next commit?](https://github.com/saromanov/unlucky-agent/wiki/S19) | Codex · Rust patch helper |
| [S18 · The accidental rename](https://github.com/saromanov/unlucky-agent/wiki/S18) | Codex · one live repair |

## Replay a failure

The [scenario catalog](https://github.com/saromanov/unlucky-agent/wiki/Scenarios) lists scripted tests. Each one recreates damage in a temporary workspace so you can compare recovery tools under the same conditions. The [results table](https://saromanov.github.io/unlucky-agent/#results) measures those tools. Live agent results appear in the write-ups above.
