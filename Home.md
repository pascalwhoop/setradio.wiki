# SetRadio

**Press play. Hear the set.** SetRadio plays long DJ sets (deep house, tech house, melodic) from YouTube's *Up Next*, audio only. It keeps 10–20 hours cached ahead, so music starts at once and plays offline. No YouTube page, no ads, no playlists to build.

You control it from the **menu bar**, from **[[Raycast]]**, or from the **`setradio` CLI** (for scripts and AI agents).

## Start in one minute

```bash
brew install --cask pascalwhoop/tap/setradio
open -a SetRadio
```

If Homebrew refuses to load it from an "untrusted tap", run `brew trust pascalwhoop/tap` once and install again.

1. Click the ▶ icon in the menu bar. The first set starts when the first download is done (1–2 minutes).
2. Optional: make recommendations personal with `setradio login chrome` (or `brave`, `edge`, `firefox`, `safari`). See [[Personal recommendations]].
3. Optional: install the [[Raycast]] extension and give Toggle / Skip / Love a hotkey.

## Pages

- [[Install]]: Homebrew, from source, what gets installed
- [[Raycast]]: the main way to control SetRadio
- [[Steering]]: love, skip, "not for me", play a link next, seed from a playlist
- [[Personal recommendations]]: use your YouTube account (Chrome, Brave, Edge, Firefox, Safari)
- [[Watch history]]: let your listening shape YouTube's picks
- [[Configuration]]: every setting
- [[CLI and agents]]: the `setradio` command
- [[Troubleshooting]]: when something doesn't play
- [[Privacy]]: what SetRadio reads, stores and sends
