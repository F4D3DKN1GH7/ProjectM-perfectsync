# projectM PerfectSync

An Android app that makes projectM visuals line up exactly with what you hear.

## How it works

The app captures music playback (e.g. Spotify), feeds it **immediately** to an
embedded projectM renderer, and plays the same audio through the speakers after
an adjustable delay (~0–2 s). By the time you hear a beat, the visuals have
already reacted to it.

```
Spotify ──► capture ──┬──► libprojectM (T+0)          ──► screen
                      └──► delay buffer ──► audio out ──► speakers
```

## Target device

Lenovo Idea Tab Pro (TB373FU), rooted with Magisk.

Spotify opts out of normal audio capture, so the app has to run as a
**privileged system app** (installed via a Magisk module) to hold
`CAPTURE_AUDIO_OUTPUT` / `MODIFY_AUDIO_ROUTING`. Those permissions also let it
route Spotify's audio *only* to the app, so the undelayed original is never
heard.

## Status

1. [ ] Confirm Spotify's capture policy allows system capture — see
   [docs/ROOTING.md](docs/ROOTING.md#step-0-check-before-rooting)
2. [ ] Root the tablet — [docs/ROOTING.md](docs/ROOTING.md)
3. [ ] Prototype: capture + delayed playback (no visuals)
4. [ ] Embed libprojectM
5. [ ] Auto-start when Spotify plays, latency slider, Magisk module packaging
