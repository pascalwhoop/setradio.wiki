# Troubleshooting

Start here: `setradio doctor`. It checks everything and prints a fix for each problem. Then `setradio status` and `setradio log 30`.

| Symptom | Fix |
|---|---|
| Menu shows *Setup needed: missing yt-dlp …* | `brew install yt-dlp ffmpeg deno` |
| Downloads fail, *HTTP Error 403*, *Sign in to confirm* | `brew upgrade yt-dlp`. YouTube changes often. SetRadio pauses downloads for 10 min after a 403 |
| *recommendations: Mix only (YouTube page changed?)* | YouTube changed its page, so SetRadio can't read Up Next. Music keeps playing from YouTube's mixes. Check for a SetRadio update, or see the pinned issue |
| Downloads stop for a while | After a failure SetRadio retries with a pause (2 min, growing to 30 min). It drops a set only when YouTube says it is gone for good |
| *config.json has an error* | A typo in the file. SetRadio keeps the old settings and never overwrites the file. `setradio doctor` shows the error |
| Music paused by itself | It pauses when headphones or AirPods disconnect, and when the Mac sleeps. Press play |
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

Open an [issue](https://github.com/pascalwhoop/setradio/issues) and paste the output of `setradio doctor` and `setradio log 50`.
