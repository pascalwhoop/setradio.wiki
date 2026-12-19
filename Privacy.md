# Privacy

- **No account, no telemetry.** SetRadio talks only to YouTube.
- **Cookies** (only after `setradio login`, which you confirm in a dialog): SetRadio reads the youtube.com cookies from the browser you chose, keeps them in memory (never on disk), reads them again every 6 hours, and sends them only to youtube.com to get *Up Next*. Downloads are always signed out.
- **Watch history** (only with `markWatched`): SetRadio reports listened sets to your YouTube history.
- **Local data:** `~/Library/Application Support/SetRadio/` holds your settings, queue, history, log and the audio cache.
- **Control socket:** only your macOS user can open it. There is no network port.

## YouTube's terms

SetRadio downloads audio with yt-dlp for your own listening. YouTube's terms restrict downloading. Use it at your own risk, and support the artists and channels you like.
