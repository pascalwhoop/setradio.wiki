# Troubleshooting

Start here: `setradio status` and `setradio log 30`.

| Symptom | Fix |
|---|---|
| Menu shows *Setup needed: missing yt-dlp …* | `brew install yt-dlp ffmpeg deno` |
| Downloads fail, *HTTP Error 403*, *Sign in to confirm* | `brew upgrade yt-dlp`. YouTube changes often. SetRadio pauses downloads for 10 min after a 403 |
| Nothing plays after install | The first download takes 1–2 min. `setradio status` shows *Downloading …* |
| *recommendations: anonymous (macOS blocks reading …)* | See [[Personal recommendations]] → First time |
| The privacy switch turns itself off | `tccutil reset SystemPolicyAppDataDetailed com.pascalwhoop.setradio`, then switch it on again |
| *no YouTube login in chrome* | Sign in to youtube.com in that browser, or name the profile: `setradio login chrome:"Profile 1"` |
| It plays a genre you don't want | `setradio ban` on it, add a deny word, or raise `minQuality` (see [[Steering]]) |
| It never plays a channel you like | `setradio config trustedChannels '["Channel"]'` |
| Two menu-bar icons | Only one SetRadio runs at a time. Quit both (`setradio quit`) and start it again |
| No icon in the menu bar | Too many menu-bar icons: macOS hides some. Use [[Raycast]] or `setradio status` |
| Uses too much disk | `setradio config maxCachedHours 8` (≈ 60 MB per hour) |

## Report a bug

Open an [issue](https://github.com/pascalwhoop/setradio/issues) with: macOS version, `yt-dlp --version`, `setradio status`, and `setradio log 50`.
