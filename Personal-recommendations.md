# Personal recommendations

By default SetRadio asks YouTube anonymously. To get the *Up Next* you see when you are signed in, SetRadio reads your YouTube login from a browser on this Mac.

```bash
setradio login chrome      # or: brave, edge, firefox, safari, vivaldi, opera, chromium
```

Before it switches, SetRadio shows a dialog: *"Use your YouTube login from Chrome?"*. Click **Use Chrome**. An agent or script can't switch your login without that click.

`setradio login chrome --check` only tests, and changes nothing. `setradio logout` goes back to anonymous.

## First time: allow access (once)

macOS protects every app's data, so the first `setradio login <browser>` fails with *"macOS blocks reading … data"*:

1. Open **System Settings → Privacy & Security**. macOS also shows a notification that SetRadio tried to access the browser's data.
2. Switch **SetRadio** on for that browser.
3. Run `setradio login <browser>` again and confirm the dialog.
4. If macOS asks to use the **"Chrome Safe Storage"** (or "Brave Safe Storage") keychain item, click **Always Allow**. The browser encrypts its cookies with that key.

**Safari** is different: it needs **Full Disk Access** for SetRadio (System Settings → Privacy & Security → Full Disk Access).

## Several Chrome profiles

SetRadio reads the default profile. If you use YouTube in another profile, name it:

```bash
setradio login chrome:"Profile 1"
```

Open `chrome://version` in that profile: the last part of *Profile Path* is the name (`Default`, `Profile 1`, …).

## Check it

```bash
setradio status     # "recommendations: personal (chrome)"
setradio upnext     # what YouTube plays after the current set, and "(signed in)"
```

## The switch turns itself off

macOS ties the permission to the app's signature. If the signature changes (a source build after a rebuild), macOS keeps a stale record and switches the permission off on every read. Fix:

```bash
tccutil reset SystemPolicyAppDataDetailed com.pascalwhoop.setradio
```

Then switch SetRadio on again. The Homebrew version is signed by a developer certificate, so its permission survives updates.

## Not supported

Arc and other browsers that yt-dlp's cookie reader doesn't know. Firefox works without the keychain step.

## What happens with your cookies

See [[Privacy]]: only youtube.com cookies are read, they stay in memory, and they are sent only to youtube.com for *Up Next*. Downloads are always signed out.
