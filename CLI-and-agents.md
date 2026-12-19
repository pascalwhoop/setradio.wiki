# CLI and agents

`setradio` controls the running app. It prints plain text for people. Add `--json` for scripts. `setradio help` lists every command.

```bash
setradio status
setradio doctor        # check the setup; paste it into bug reports
setradio version
setradio queue
setradio next "https://youtu.be/..."
setradio search "ben böhmer live"
setradio why "<url>"
```

It is built for AI agents too (Claude Code, Codex, …). Point your agent at [AGENTS.md](https://github.com/pascalwhoop/setradio/blob/main/AGENTS.md): it has the contract, every command and recipes. Example request: *"Queue three Kerri Chandler sets next and ban anything from channel X."*

The CLI talks to the app over a Unix socket that only your user can open. There is no network port. Some changes need you: `setradio login` waits for your click in a dialog, and `cookiesFromBrowser`, `markWatched` and `ytdlpPath` can only be changed in `config.json`.
