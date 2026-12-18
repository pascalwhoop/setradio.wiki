# Configuration

Settings live in `~/Library/Application Support/SetRadio/config.json`. Change them with `setradio config <key> <value>`. That applies at once, with no restart. *Edit settings…* in the menu opens the file in your editor.

| Key | Default | Meaning |
|---|---|---|
| `seeds` | 7 classic house sets | Video ids that define the starting sound |
| `seedPlaylists` | `[]` | Playlist URLs. Every set in them becomes a seed |
| `cookiesFromBrowser` | `null` | Set by `setradio login`. See [[Personal recommendations]] |
| `markWatched` | `false` | Report listened sets to your YouTube history. See [[Watch history]] |
| `minCachedHours` | `10` | Start downloading below this |
| `maxCachedHours` | `20` | Stop downloading at this (about 60 MB per hour of audio) |
| `minSetMinutes` / `maxSetMinutes` | `40` / `240` | Only sets of this length |
| `minQuality` | `2` | Quality bar. Higher = stricter. `setradio why <url>` shows a set's score |
| `trustedChannels` | `[]` | Always accept these channels |
| `blockedChannels` | `[]` | Never play these channels |
| `denyWords` | a list | Whole words in the title or channel that block a set (genres, artists) |
| `ytdlpPath` | `/opt/homebrew/bin/yt-dlp` | SetRadio also looks in `/usr/local/bin` and `~/.local/bin` |

Examples:

```bash
setradio config maxCachedHours 8
setradio config denyWords "$(setradio config denyWords --json | jq -c '.result.denyWords + ["afro house"]')"
```
