# Configuration

Settings live in `~/Library/Application Support/SetRadio/config.json`. Change them with `setradio config <key> <value>`, which applies at once. Or open the file with *Edit settings…* in the menu: saved changes apply within a minute. If the file has a typo, SetRadio keeps the previous settings, never overwrites the file, and `setradio doctor` shows the error.

`cookiesFromBrowser`, `markWatched` and `ytdlpPath` can't be set with `setradio config`: use `setradio login`/`logout`, or edit the file. That way no script can change what SetRadio reads or runs.

| Key | Default | Meaning |
|---|---|---|
| `seeds` | 7 classic house sets | Video ids that define the starting sound |
| `seedPlaylists` | `[]` | Playlist URLs. Every set in them becomes a seed |
| `cookiesFromBrowser` | `null` | Set by `setradio login`. See [[Personal recommendations]] |
| `markWatched` | `false` | Report listened sets to your YouTube history. Edit the file to change it. See [[Watch history]] |
| `minCachedHours` | `10` | Start downloading below this |
| `maxCachedHours` | `20` | Stop downloading at this (about 60 MB per hour of audio) |
| `minSetMinutes` / `maxSetMinutes` | `40` / `240` | Only sets of this length |
| `minQuality` | `2` | Quality bar. Higher = stricter. `setradio why <url>` shows a set's score |
| `trustedChannels` | `[]` | Always accept these channels |
| `blockedChannels` | `[]` | Never play these channels |
| `denyWords` | a list | Whole words in the title or channel that block a set (genres, artists) |
| `softDenyWords` | `90s`, `80s`, `jazz`, `piano`, `podcast` | Block a set only from an untrusted channel whose title has no house, techno, set or DJ context. "Jazz House Session" passes, a jazz piano mix does not |
| `ytdlpPath` | `/opt/homebrew/bin/yt-dlp` | SetRadio also looks in `/usr/local/bin` and `~/.local/bin` |

Examples:

```bash
setradio config maxCachedHours 8
setradio config denyWords "$(setradio config denyWords --json | jq -c '.result.denyWords + ["afro house"]')"
```
