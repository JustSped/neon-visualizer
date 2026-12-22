# Neon DAW Visualizer: project notes

A music visualizer web page styled like a glowing CRT FL Studio playlist. A 3D anime girl dances on the "SCREEN" track while the waveform, scopes, spectrum and note roll react to the song. Live at https://justsped.github.io/neon-visualizer/ (GitHub Pages, `main` branch, repo root).

## Layouts
Three layouts share the audio, 3D and look code. `VIEW` (localStorage `ndv-view2`) picks one; the Visuals menu has the switch. `onStage()` means "not the Playlist"; `onVid()` means the lyric video.
- **Lyric video (default, `video`):** a 9:16 frame made for TikTok, drawn by `drawVideo()`. Top 54% = a lyric edit in one of seven styles (`TPL`): `tSil()` color cards with a black dancer, `tCut()` two inks that flip where text and dancer overlap, `tDisc()` album cover on a spinning disc over water, `tDuo()` two dancers with speech bubbles, `tEdit()` fast cuts with yellow subtitles, `tDaw()` a producer timeline. `tplNow()` picks one per song unless the user chose one (localStorage `ndv-tpl`). `cue()` returns the words being sung (or the title counted in on the beat), `fig()` renders the dancer once per frame and styles reuse it, `cutTo()` times the shots; close shots follow her head. `tRage()` is the seventh style (photocopy look, slammed words). Bottom 46% = `score()`: notes from `sense()` as sheet music, `scoreSoft()` a floating staff for soft and medium songs, `scoreRoad()` a road of five rails with notes flying at the viewer for hard songs (the user did not like a piano keyboard here). `loadLyrics()` gets timed lyrics from lrclib.net when a song starts; `parseLRC()` spreads the words over each line. On wide windows the controls sit beside the frame (`body.side`), on phones they cover the bottom and hide. `recB` records the canvas to a 1080x1920 file with no sound (Spotify audio must not be saved). Do not commit lyrics to this repo.
  - **`HEAT` (how hard the song hits, 0 to 1)** scales everything: `heatStart()` seeds it when a song starts from the saved value (localStorage `ndv-heat2`) or by running `songScan()` on the song's official 30 s Deezer preview (search is JSONP in a sandboxed iframe, no key; the preview is decoded in memory, never played or kept). The match needs the same title, artist and length, so sped-up or slowed edits get their own tempo. `scanHeat()` weighs loudness, bass share, tempo and hi-hats (fitted to a hand ranking of the user's liked songs; Deezer's own loudness alone ranked them badly). `heatStep()` corrects it from hits per second, bass, density and tempo. `HEAT.cat` (hard/mid/soft) picks the style pool (`POOL`), `HEAT.now` sets cut speed and effect strength. `HEAT.bpm` also starts the beat clock on the first hit and guides `BT.estimate()`.
  - **Beat effects:** `fxTop()` (punch, shake, slices, ghosts, one negative flash per bar on hard songs; keep flashes under 3 per second), `fxAll()` (shards, rings, speed lines, floating lights on soft songs). All off with reduced motion.
- **Full screen poster (`stage`):** full-bleed poster scene, drawn straight into `led` by `drawStage()` -> `renderWall()`, with the CRT effect off (`crt` uniform 0). `stageBG()` draws the color field, sun and beat rings; `drawTitle()` the giant song title behind her (each letter follows one of the 24 bands in `bv`); `ribbon()` the five-line staff that wraps behind and in front of her; `sense()` finds single notes in the spectrum (`spawn()`), 10 lanes by pitch. `mkPal()` builds a palette from album-cover hues (`coverColors()`), balanced by luminance; the Color button cycles `SPALS`. `stageAuto()` keeps the Poster look and switches to the song's own look for 16 beats on drops or about every 48 beats. `quality()` lowers the render size when frames are slow. `restless()` hides the controls (`body.quiet`) after 4 s of music.
- **Playlist (`daw`):** the original CRT FL Studio-style layout, drawn by `draw()`.
Interface fonts are Dela Gothic One and Zen Kaku Gothic New; interface colors are the CSS variables set in `applyColor()`.

## Files
- `index.html`: the whole app in one file (HTML, CSS and JS, no build step).
- `steampunk-girl-rigged.glb`: the default 3D girl. Mixamo-rigged (34 bones, `mixamorig:*`) with 7 dance clips: step, snake, wave, locking, slide, robot, running. Hips x/z keep the weight shifts; only loop drift and slow travel are removed in `setupRig()`. Skin weights were hand-fixed so the shorts and sweater hem don't follow the arms.
- `mixamo/`: the cleaned OBJ upload that was rigged on Mixamo (kept for re-rigging).

## Run locally
`python3 -m http.server 8000`, then open http://127.0.0.1:8000/. Spotify sign-in only works on the live URL, because the Redirect URI is registered for it. Add `http://127.0.0.1:8000/` to the Spotify app's Redirect URIs to test sign-in locally.

## How it works (search `index.html` for these names)
- **Rendering:** a 2D canvas (`ui`/`g`) draws the DAW, then a WebGL CRT shader adds barrel bend, chromatic aberration, bloom, scanlines and grain. The SCREEN track is drawn by `renderWall()` into the `led` canvas.
- **Audio input:** Spotify audio is DRM-locked, so the visualizer hears music through `listen('tab')` (getDisplayMedia tab audio, desktop Chrome/Edge) or `listen('mic')`. The audio goes into `bus`, then `an` (AnalyserNode 4096) plus left/right analysers.
- **Beat tracking (`BT`):** a ScriptProcessor computes an onset envelope at about 86 Hz from low and high bands. `estimate()` finds the tempo by autocorrelation (68–185 BPM, prior near 120, with half/double-tempo correction). `phaseFit()` and the PLL keep the beat clock locked to the music. `BT.step()` fires beats; `BT.frac` is the position inside the current beat. `BT.LEAD` is the timing offset (currently -0.03 s); `BT.nudge` is the SYNC shift in ms on top of it (+ = later). `BT.autoSync()` sets it by default from where strong hits land on the clock, the output or mic latency and the frame time; the −/+ buttons switch to a manual value, saved in localStorage `ndv-sync` (no key = Auto). `BT.energy` drives drop detection.
- **Globals the visuals use:** `beats` (count), `bs` (beat envelope), `phase`, `bpm`, `glitch`, `jump`, `dropNow`.
- **3D (three.js 0.164.1):** `load3D()` and `setupRig()` analyse each dance clip's hips bounce (period `P`, phase `phi`). `animRig()` runs its own smooth clock (`R.clk`) that eases toward the beat clock, picks half/normal/double time so clips stay near their natural speed, holds the pose on the beat, and switches dance every 32 beats or on a drop. The robot and locking clips are skipped. `scene3D()` holds the cameras (bar-timed cuts between 5 angles) and `faceFX()` the eye flares and trails.
- **Looks (`vibe`):** neon, disco, rush, daylight, noir, ink, kaleido. `chooseVibe()` auto-picks one per song from tempo, key (Krumhansl), bass share and dynamics after about 6 s. `vibeBG()` draws backgrounds, `vibePost()` and `inkPass()` the post effects. The Visuals menu has a tile for each (`setLook()`). The key `neon` is shown as "Poster".
- **Spotify (`SP`):** PKCE sign-in (Client ID `ebb46cace05c4254b265e66a8a047324`, Development Mode: Premium owner, max 5 users, search limit 10, use `/playlists/{id}/items` not `/tracks`). The panel offers search, playlists, liked and recent, plus "Play on" through Spotify Connect or the Web Playback SDK in the browser.
- **Other:** Milkdrop (Butterchurn), Style (AMV/Sketch/Clean), Color palettes, Picture upload, 3D model upload (IndexedDB `ndv`).
- **Test hook:** `window.ndvDebug` (`bt`, `m3`, `scene`, `vibe`).

## Known limits and ideas
- Beat sync was tested on TikTok clips; tune `BT.LEAD` if real songs feel early or late.
- Spotify gives no audio-analysis data to new apps, so everything comes from listening.
- Phones can't share tab audio; they use the mic.
- Ideas: per-song cue memory, smoother camera motion, more dance clips from Mixamo (download "Without Skin" and merge with the gltf-transform script approach).

## Conventions
- Keep it a single `index.html` with pinned CDN libraries (jsdelivr/unpkg) and no build step.
- Commit as `JustSped` and push to `main`; Pages redeploys in about a minute.
