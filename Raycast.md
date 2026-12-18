# Raycast

Raycast is SetRadio's UI. The extension shows what's playing, what's next and what played, with thumbnails, and it gives every action a shortcut.

## Install the extension

Until it is in the Raycast Store:

```bash
git clone https://github.com/pascalwhoop/setradio && cd setradio/raycast-extension
npm install && npm run dev      # imports the extension into Raycast; Ctrl-C when it says "ready"
```

## Commands

| Command | What it does |
|---|---|
| **SetRadio** | Now playing, Up next, Recently played. ⏎ play/pause, ⌘→ skip, ⌘L love, ⌘⌫ not for me, ⌘O open on YouTube, ⌘Y details (why a set was picked) |
| **Search Sets** | Search YouTube for DJ sets. ⏎ play next, ⌘⏎ play now, ⌥⏎ steer the station toward it |
| **Toggle Play/Pause** | Hotkey command |
| **Skip** | Next set |
| **Love Current Set** | More like this: it becomes a strong seed and its best match plays next |
| **Not for Me** | Skip and never play it again. Two of these from one channel block the channel |
| **Jump Forward / Back 5 Minutes** | |
| **Play Copied Link Next** | Copy a YouTube link (from a friend, a chat), then run this |
| **Steer from Copied Link** | Like the above, but it changes the direction of the station |

## Suggested hotkeys

Raycast → Settings → Extensions → SetRadio → Record Hotkey. For example: Toggle `⌥⌘P`, Skip `⌥⌘→`, Love `⌥⌘L`, Not for Me `⌥⌘⌫`.

SetRadio also registers with macOS Now Playing, so the play/pause media key and Control Center can control it.
