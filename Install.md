# Install

## Homebrew (recommended)

```bash
brew install --cask pascalwhoop/tap/setradio
```

This installs `SetRadio.app` in `/Applications`, the `setradio` command, and the three tools SetRadio needs: **yt-dlp** (downloads), **ffmpeg** (audio) and **deno** (yt-dlp needs it for YouTube).

Requirements: macOS 14 (Sonoma) or later. Apple Silicon and Intel. The app is signed and notarized by Apple, so it opens without warnings.

If Homebrew says it refuses to load the cask from an untrusted tap, run `brew trust pascalwhoop/tap` once, then install again.

Start it with `open -a SetRadio`. The ▶ icon appears in the menu bar. SetRadio has no window and no Dock icon.

**Open at login:** click the menu-bar icon → *Open at login*.

**Check your setup:** `setradio doctor` checks the tools, the data folder, your settings, the login and YouTube's Up Next, and prints a fix for each problem.

## Update

```bash
brew upgrade --cask setradio
brew upgrade yt-dlp        # do this when downloads start to fail: YouTube changes often
```

## From source

```bash
git clone https://github.com/pascalwhoop/setradio && cd setradio
brew install yt-dlp ffmpeg deno
./build.sh --install       # app to ~/Applications, CLI to ~/.local/bin/setradio
```

Needs Swift 5.10+ (Xcode or the Command Line Tools). A source build is signed ad hoc, so macOS forgets the browser permission after every rebuild, unless you sign it with your own stable certificate (see [[Personal recommendations]] and the README).

## Uninstall

```bash
brew uninstall --cask setradio            # keeps your settings and cache
brew uninstall --zap --cask setradio      # also deletes ~/Library/Application Support/SetRadio
```
