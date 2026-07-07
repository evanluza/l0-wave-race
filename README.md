# L0 WAVE RACE

A lost Nintendo 64 demo (2026) — an original Wave Race 64–style jet-ski racer by **L0 ENTERTAINMENT**.

Single self-contained file: `index.html` (Three.js loaded from CDN). No build step.

## Run it
Open `index.html` in a browser, or serve the folder:
```
cd l0-wave-race
python3 -m http.server 8000
# then open http://localhost:8000
```

## The WYB music track
Drop your song file into this folder named **`WYB`** with an audio extension:
```
l0-wave-race/WYB.mp3      (or WYB.m4a / WYB.ogg / WYB.wav)
```
It starts automatically on "GO!", plays through the race once, and fades out on the
ending screen. If no `WYB.*` file is found, a built-in chiptune plays instead so the
game is never silent.

> Browsers block autoplay until the first interaction — that's why the song begins
> right after you PRESS START (which is the user gesture that unlocks audio).

## Controls
- **Desktop:** `ENTER` to start · `←` / `→` to steer
- **Mobile:** tap screen to start · touch left / right half to steer
- The jet ski auto-accelerates. No brake, drift, boost, or jumps.

## The loop
PRESS START → 3·2·1·GO! → pass Racer #1 (rank 2/4) → collect coins →
pass Racer #2 (rank 1/4, clear water ahead) → cross the FINISH → YOU WIN! →
MORE COMING SOON → back to PRESS START.

## Dev note
Append `?auto` to the URL to skip the title and start a race immediately;
`?auto&t=12` jumps the race clock to 12s; `?auto&win` / `?auto&outro` jump to those
screens. Used for testing only — ignored in normal play.
