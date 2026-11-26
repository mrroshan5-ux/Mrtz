# Mrtz
[01-lowpoly-3d-explainer-video.md](https://github.com/user-attachments/files/35473300/01-lowpoly-3d-explainer-video.md)
---
name: lowpoly-3d-explainer-video
description: Build a vertical 9:16 low-poly 3D explainer animation (three.js) synced to a user's voiceover, with Persian subtitles, short 3D-anchored labels and synthesized modern SFX.
---

# Low-poly 3D explainer video (three.js, Persian)

Produces a social-ready 1080x1920 30fps MP4: a bright low-poly 3D world (highways, cars, buildings, trees, fog) where a moving camera *shows* everything the story says. On-screen text is limited to short labels anchored to 3D objects plus Persian subtitles or captions. SFX are synthesized in code.

## 0. Intake — ALWAYS ask first, before any other work
Use AskUserQuestion (one call) to ask:
1. **Do you have a voiceover file for this video?**
   - Yes → ask them to upload it along with its exact transcript. Use **Voice mode** (sections 3 and 7a).
   - No → use **No-voice mode** (section 3b): the animation runs on music plus SFX, with on-screen Persian captions telling the story.
2. Target length, if the user did not give one (default 15 to 20 s), and whether a reference video should guide the style.
3. Music: in No-voice mode, offer to synthesize an original music bed (default) or to leave music to the user's edit. In Voice mode, the default is SFX only; the user adds music later.

Do not start building until these are answered, unless the user is clearly away. In that case, take the defaults and say so.

## 0b. Working rules
- Save tokens: inspect a reference video with contact sheets (`fps=2`, `tile=8x3`, timestamps burned in) plus a few 12fps strips around cuts — never every frame.
- Use a reference only to learn style (rhythm, camera, labels, hierarchy). Never copy its content, and never draw real brand logos or brand-identifying UI (use a generic pin or car icon; brand names may appear as plain text only).
- Ask before installing anything, and ask when something is ambiguous (which file is voice vs reference, music source, etc.).
- For long videos, show a 15-second sample first. Build the full-length version only after the user approves.

## 1. Style spec (learned from the approved reference)
- **Palette:** sky/fog `#E8EBEE`, ground `#E6E0D2`, asphalt `#50555E`, lane marks `#F2F2EE`, green verges `#34B866`, buildings in light greys/beiges, olive icosahedron trees, cars white/grey/black boxes with a darker cabin. Traffic-layer stripe on the road edge: green `#1FC46B`, orange `#FF9F1C`, red `#E8323C`. Data/phones are blue `#2F7BF6` billboard discs with a white ring and a thin stem.
- **Lighting:** HemisphereLight plus a directional sun with PCFSoft shadows, ACES tone mapping, linear fog (250 to 1300; raise it for high crane shots).
- **Camera:** hard cuts every 2 to 5 s, aligned to sentence or idea boundaries (on a bar downbeat in No-voice mode). Within a shot, use a continuous dolly, crane or orbit (keyframes with easeInOut, or linear for constant drift). Vary angles: hero crane, road-level push, straight top-down whip, side tracking, chase cam, very high crane-out.
- **Labels:** white rounded pill, dark text, 2.5px leader line to a projected 3D point. Pop in with an ease-out-back scale. Clamp them on-screen (x within the pill half-width plus 24px; y between 170 and 1340). For negatives, add a red ⨯ badge.
- **Title pill:** centered at y≈300, dark or accent background, for the idea of the moment.
- **Big data card:** dark card with a large number in Estedad, a unit and a colored subline, leader line to the target (for example 70 → 20 km/h).
- **HUD chip (bottom-left):** live value with a colored bar.
- **Subtitles:** dark pill at y≈1440, Vazirmatn 800 44px, chunks of at most 4 words or about 20 chars, broken at punctuation. Already-spoken words white, the current word bright, future words 38% white. Draw each word separately, right-to-left, with `direction='rtl'`. Never animate per letter, because Persian letters join.
- **Safe areas (9:16):** keep text out of the top 150px and below about 1500px.

## 2. Environment setup (sandbox blocks pypi/npm/HF/CDNs; GitHub works)
- **Fonts:**
  - Vazirmatn: `curl -L https://github.com/rastikerdar/vazirmatn/releases/download/v33.003/vazirmatn-v33.003.zip`
  - Estedad: `GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/aminabedi68/estedad` (use the ttf folder). If the clone is refused, call `add_repo` first.
  - Install them to `~/.fonts` and also load them with `@font-face` in the page, with hidden divs to force loading.
- **three.js:** `git clone --depth 1 --filter=blob:none --sparse --branch r160 https://github.com/mrdoob/three.js three && git -C three sparse-checkout set --no-cone /build/three.module.js`, then symlink it next to the page.
- **Renderer:** use the preinstalled Playwright + Chromium (`/home/claude/.npm-global/lib/node_modules/playwright`). Launch args `--use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist` give WebGL2 with MSAA. Serve the folder with `setsid nohup python3 -m http.server 8123 &` (ES modules need http). Re-check that it is alive before each render.
- **Whisper without pip/HF (Voice mode only):** download two GitHub release assets:
  - `https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.12.0/sherpa-onnx-v1.12.0-linux-x64-shared.tar.bz2`
  - `https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-turbo.tar.bz2`
  - Run with `LD_LIBRARY_PATH=$B/lib $B/bin/sherpa-onnx-offline --whisper-encoder=turbo-encoder.int8.onnx --whisper-decoder=turbo-decoder.int8.onnx --tokens=turbo-tokens.txt --whisper-language=fa --whisper-task=transcribe --num-threads=2 segs/*.wav`. Pass many wavs in one call so the model loads once.

## 3. Voice mode: word-accurate timing (critical: an energy-only alignment was off by ~1.3 s on average)
sherpa's Whisper returns no timestamps and truncates long inputs, so use anchor alignment:
1. Convert the voice to 16 kHz mono. Compute a 10 ms dB envelope. Cut the audio at the deepest energy dips into segments of 1.4 to 2.8 s, padded with 0.2 s of silence. Record each segment's speech onset.
2. Make a second segmentation that cuts at the midpoints between the first set of cuts (deepest dip within ±0.4 s). Transcribe both sets, roughly RTF 0.9 on 2 cores.
3. Normalize the text: ي→ی, ك→ک, drop ZWNJ, punctuation and spaces, convert Persian digits to ASCII. For each segment, Smith–Waterman the hypothesis against a ±260-char window of the reference transcript (match +2, mismatch −1, gap −1.5).
4. Build each anchor as (segment speech onset, reference char index of the first matched char minus the leading unmatched hypothesis chars).
5. Keep the longest monotonic chain where consecutive anchors imply 6 to 24 chars/s. That gives about one anchor per second.
6. Word start and end times come from piecewise-linear interpolation of char index → time. Write `words.json` as `[{w,s,e}]`.
- Fix obvious typos in the user's transcript (missing spaces, numbers) before aligning. Display numbers in Persian digits.
- If the visuals were already built on older timings, do not rewrite every constant. Compute a smoothed time-warp (old → new offsets per word, Gaussian σ≈0.35 s, monotonic). Render frame `t` with the scene at `WARP[t]`, but draw subtitles from the new word times in real time. Map SFX event times through the inverse warp.

## 3b. No-voice mode: beat-driven storytelling
1. Write a short **beat script** in Persian: hook question, then 3 to 5 mechanism beats, then a payoff line. Each beat is one caption of at most 7 words and one clear 3D action.
2. Choose a tempo (about 100 to 120 BPM). Lay the timeline on the beat grid: cuts on bar downbeats, key reveals on beats, captions held for at least 1.2 s plus about 0.06 s per character.
3. Captions reuse the subtitle pill as full lines (no word highlighting): they pop in on a beat and fade out before the next cut. Generate `CAPTIONS=[{t0,t1,text}]` instead of `words.json`.
4. The first frame must already show motion plus the hook caption. End on a payoff title pill held for at least 1.5 s.
5. Compute SFX and music from the same beat grid so visuals, SFX and music hit together.

## 4. Scene architecture (single `index.html`, deterministic `window.render(t)`)
- **Road:** a CatmullRom centerline (z from 300 to about −2600, gentle x sway). A `frame(s)` helper returns position, tangent and normal; `at(s, offset, y)` gives a world point.
- **Road geometry:** ribbons built from offset strips, plus instanced lane dashes, median barrier, light poles with lamp heads, overpasses, a sign gantry carrying a camera and a sensor, a tunnel shell, a parking lot, and cross streets.
- **Scenery:** instanced boxes for buildings, a taller skyline at the far end, and icosahedron trees. Exclude buildings and trees from special areas such as the parking lot.
- **City grid** (for routing and ride-hailing topics): jittered grid nodes, street boxes along the edges, blocks of buildings, Dijkstra by distance vs by time, edge labels that flip from km to minutes, path boxes that grow along a route, and a traveling dot.
- **Traffic:** one InstancedMesh for car bodies and one for cabins (some trucks). Position is an analytic function of time, `s = s0 + v·t`, wrapping per zone. A jam zone has dense, slow cars. `updateTraffic(t, dotScaleFn, keepFn)` also places the phone-dot billboards (orient them with `camera.quaternion`). To slow traffic, pass a time-warped clock (integrate a speed factor).
- **Per-shot dynamic objects:** register them in `dyn[]` and hide all of them every frame. This covers segment overlay ribbons (transparent colors), segment bars, stripe overlays, ghost "historical" cars (translucent purple instanced), special cars and dots, uncertainty circles and rings, raw-GPS rings, direction cones, and satellites with dashed beams.
- **Shots:** `shot(a, b, lt => {...})`. Each shot sets the camera with `camPath(lt, keys)` (lerp position and lookAt, fov, optional roll), updates traffic and dynamic objects, then draws 2D UI. In Voice mode, times come from `Wt(word, after)`, which looks a word up in words.json; in No-voice mode they come from the beat grid. One shot per idea; whatever the story names must appear in 3D at that moment.
- **2D overlay:** a second canvas above the WebGL canvas for labels, pills, cards, HUD and subtitles. Project 3D points with `vector.project(camera)`.
- **Night/day:** `setNight(k)` lerps the background, fog, hemisphere and sun intensities, and exposure. Reset it to day every frame.

## 5. Pitfalls already hit (check these every time)
- **Z-fighting flicker ("streets flickering"):** never put layers within a few cm of each other. Ground uses `polygonOffset` (factor and units 6). Suggested heights: cross streets 0.06, verges 0.2, road 0.25, lane marks 0.32 to 0.33, traffic stripe 0.36, overlays 0.5 or more, rings 0.6 or more, graph streets 0.3. Also use `logarithmicDepthBuffer: true`. To verify, render three consecutive frames and compare crops.
- **Shadow shimmer:** use a fixed shadow-frustum size by camera height (170/480/1150) and snap the sun target to the shadow texel grid before setting it.
- **Labels pointing to empty sky:** call `camera.updateMatrixWorld(true)` right after `lookAt`, before projecting.
- **Mutated shared colors:** `scene.background = SKY.clone()`. Never lerp a shared Color in place, or night "leaks" into later frames of a worker.
- **Wrong winding:** ribbon indices must face up (otherwise the road disappears and the ground shows through).
- **Camera collisions:** keep chase and GPS cameras clear of gantries and bridges (move the props or pick another hero car). For narrow 9:16 frames, prefer cameras that look *across* the road when three things must be visible at once.
- **Billboards** update from the previous frame's camera if traffic is updated before `camPath`. This is acceptable, but prefer calling camPath first.

## 6. Rendering
`render.js` (Playwright) has three modes:
- `events`: dumps `window.EVENTS()`.
- `stills t1,t2,... dir`: QA frames. Make contact sheets with ffmpeg `scale=270:-1,tile=8x3`.
- `video startFrame endFrame out.mp4`: screenshots JPEG q94 piped as `image2pipe` mjpeg into `libx264 -crf 15`.

Run one worker per CPU core over contiguous frame ranges, then concat. Expect about 1 s/frame/worker on SwiftShader (≈5 min for 20 s and ≈1 h for 117 s, on 2 cores). Always QA with stills across every shot before the long render.

## 7. Audio
### 7a. SFX (synthesized with numpy, 48 kHz stereo)
- **Catalog:** whoosh (moving bandpass noise sweep, panned), swoosh, pop (pitch-drop sine and click), tick, thump, impact (sub kick, noise and reverb), boom, drop (sub pitch-drop), riser (auto-length to the next hit), glitch (bitcrush and square stutter), slash, blips, beam, lock (two-tone confirm), slowdown (tape stop), swarm (granular ticks), counter (accelerating ticks), snapSeq/popSeq/flipSeq (rising sequences), sweep, alarm (detuned chord stab), rise, question (up-bloop), snap, swarmIn, draw (scribble), chime (FM bell), pinDrop.
- **Variation:** randomize pitch, length and pan per event so nothing repeats identically.
- **Placement:** put a whoosh on most cuts, and drop the transition SFX if a whoosh already lands within 0.45 s.
- **Voice mode mix:** voice `loudnorm=I=-15:TP=-1.5`, SFX ×0.45, `amix normalize=0`, `alimiter 0.89`, AAC.
- **Stem:** always deliver the SFX stem as a separate WAV so the user can add music in their own edit.

### 7b. Music bed (No-voice mode; synthesized, original, no samples)
- Use the same tempo as the beat grid. Layers:
  - sub/808 kick on beats 1 and 3 (sine about 55 Hz with a pitch drop)
  - clap or snare on beats 2 and 4 (noise burst plus tone)
  - closed hats on 8ths with light 16th variation (high-passed noise, velocity variation)
  - pluck arpeggio over a 4-chord minor progression (saw or square through a lowpass envelope, light delay)
  - soft pad (detuned saws, slow attack)
- **Arrangement:** intro with a rising filter, full groove from the first cut, a 1-bar riser plus drop into the payoff, short outro tail.
- **Mix:** sidechain-duck the pad and pluck under kicks. Put SFX on top (×0.6), then `alimiter 0.89`. Deliver music and SFX stems separately as well.

## 8. Delivery
- Final encode: `libx264 -preset slow -crf 18 -maxrate 16M -pix_fmt yuv420p -movflags +faststart`.
- Attachment limit is 30 MiB. If larger, send a 2-pass ~1.75 Mbps full-length preview, plus the HQ file split losslessly (`-c copy -f segment -segment_time 39`).
- Send the stems.
- In the reply, briefly list what each section or beat shows, and state any limits honestly (for example, timing precision).
