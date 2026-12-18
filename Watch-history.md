# Watch history

Listening in SetRadio doesn't reach your YouTube account. So YouTube's recommendations (in SetRadio and in your browser) don't learn from it. To change that:

```bash
setradio config markWatched true
```

After 10 minutes of a set, or when you love it, SetRadio tells YouTube once that you watched it. It shows in YouTube → History, where you can delete it as usual. Skipped and banned sets are never reported. If the Mac is offline, it retries 10 minutes later.

Needs [[Personal recommendations]] (`setradio login <browser>`). Off by default, because it writes to your Google account.
