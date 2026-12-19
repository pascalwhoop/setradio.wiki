# Steering

SetRadio follows YouTube's *Up Next* chain from the set that is playing. You steer it with a few actions. Each works from the menu bar, [[Raycast]] or the CLI.

| You want | Do | CLI |
|---|---|---|
| More like this | **Love** (♥) | `setradio love` |
| Not now | **Skip** | `setradio skip` |
| Undo a skip | Previous-track key, or ⏮ in Control Center | |
| Never again | **Not for me** | `setradio ban` |
| Play a link next | Copy it, then *Play copied link next* | `setradio next "<url>"` |
| Play it right now | | `setradio playnow "<url>"` |
| Change direction | Copy a set or playlist link, then *Steer* | `setradio seed "<url>"` |
| Your own sound from a playlist | Add it as a seed playlist | `setradio seed "https://youtube.com/playlist?list=..."` |

**Seeds:** loved sets count most (3×), sets you played to the end count 2×, and seed playlists and the built-in seeds count 1×.

## Why did this play? Why didn't that?

```bash
setradio why "<url>"        # the quality score, rule by rule
setradio filtered           # recent recommendations that were dropped, with the reason
setradio candidates         # what downloads next, best first
```

SetRadio prefers to miss a good set than to play filler (AI mixes, "deep house vibes vol. 31", mood compilations). If it is too strict for you:

```bash
setradio config trustedChannels '["Some Channel"]'   # always accept this channel
setradio config minQuality 1                          # looser (default 2)
setradio config blockedChannels '["Some Channel"]'   # never play this channel
```

To keep a genre out, add a deny word: `setradio config denyWords` shows the list (see [[Configuration]]).
