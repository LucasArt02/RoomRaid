# Room Raid

AR laser tag in the mobile browser. The phone's rear camera is the map: aim the crosshair at a real person and shoot. Two phones play a match over a 4-letter room code.

Live: https://lucasart02.github.io/RoomRaid/ (GitHub Pages from `main`, root). Every push to `main` redeploys in a minute or two.

## Origin

Recreated from an Instagram reel of an AR shooter: camera passthrough with a cyan tint, a blue rifle in the bottom right, a vertical health bar on the left, pause and timer at the top, a round fire button under the left thumb, floating damage numbers (normal around 39, headshots around 91), a red screen-edge flash when you get hit, and players chasing each other around a real office. All code and art here is original; nothing was copied from that game.

## Stack

- One file: `index.html` (HTML, CSS and an ES module script). No build step.
- Person detection: MediaPipe Tasks Vision 0.10.14 `ObjectDetector` with `efficientdet_lite0` (float16), `categoryAllowlist: ['person']`, GPU delegate falling back to CPU. Loaded from cdn.jsdelivr.net, model from storage.googleapis.com. Runs about every 66 ms.
- Multiplayer: PeerJS 1.5.4 (cdnjs) over WebRTC data channels, using the free public PeerJS signalling server. Host peer id is `roomraid-v1-<CODE>`.
- Font: Chakra Petch (Google Fonts). The grenade icon and four of the guns are inline SVG; six guns are 3D models drawn with WebGL (see "3D viewmodels"), with their SVG art as the fallback. The thrown grenade and the explosion are drawn on the `#fx` canvas.
- Sounds: the six kit guns play WAV files from `assets/guns/<id>/`; everything else (the other four guns, hits, grenades, UI) is synthesised with WebAudio.
- Assets: the 3D models (`model.glb`) and gun sounds (`*.wav`) in `assets/guns/` come from the owner's own asset kit (procedurally built stylised models and synthesised sounds, delivered as RoomRaid.zip, which is git-ignored). `assets/guns/README.md` lists the file names so new guns can be added.

## How it works

- `CFG` holds the match rules only: match length 180 s, 5 kills to win, 3 s respawn, 2.5 s spawn protection.
- `WEAPONS` holds the 6 guns, all from the owner's kit. Each entry has `id`, `name`, optional `short` (label for cards, slots and the SWAP button; `wLabel(w)`), `cls`, `desc`, `mode` (`auto`, `semi`, `burst` with `burst` count and inner `brpm`, `pump` with `pellets`), `rpm`, `mag`, `dmg [min,max]`, `head` multiplier, `reload` ms, `kick` and `kd` (kick strength and duration, fed to CSS vars `--k` and `--kd` and to the 3D kick), `snd` (list of `[dur, lowpassHz, gain]` noise layers, the synth sound), `accent`, loadout stat `bars`, `mu` (muzzle position on the barrel axis, used to place `#flash`), `fs` (flash scale), optional `scope` and `heavy`, `kit:true` for guns with a model and sounds in `assets/guns/<id>/`, `cyc:[startMs, lengthMs]` for manual actions (bolt or pump cycle after each shot, in time with `cycle.wav`), and `art(accent)` which returns the SVG.
  - Roster (grid order):

    | id | Name | Class | Fire | Mag | Damage | Head | Reload | Look |
    |---|---|---|---|---|---|---|---|---|
    | an94 | AN-94 | Assault rifle | 2-round hyperburst, 1800 inner, 750 between bursts | 30 | 30-38 | 2.0 | 2100 | 3D |
    | halberd | HALBERD .50 | Sniper | bolt, 45, scope | 5 | 95-110 | 2.5 | 3000 | 3D (kit bolt-action model) |
    | r870 | REMINGTON 870 MCS (cards: 870 MCS) | Pump shotgun | pump 65, 8 pellets | 6 | 13-17 per pellet | 1.3 | 2800 | 3D |
    | scarh | SCAR-H | Battle rifle | auto 600 | 20 | 36-44 | 2.0 | 2300 | 3D |
    | msmc | MSMC | SMG | auto 1000 | 30 | 20-28 | 1.6 | 1900 | 3D |
    | lsat | LSAT | LMG (heavy) | auto 700 | 100 | 27-35 | 1.8 | 4800 | 3D |

  - The roster is only the six kit guns (owner's choice). Grid order: AN-94, SCAR-H, MSMC, 870 MCS, LSAT, HALBERD .50, in a 3 x 2 grid. Each still carries SVG `art`, used only as the fallback when WebGL or the model fetch fails.
  - Art is drawn as a flat side profile in local units (u from muzzle to stock, v down, bore at v=0) with helpers `R`, `P`, `O`, `rows`, `grip`, `handMain`, `handFore`. `GM` is the matrix that tilts it into the first-person view inside the 600x420 `#gunSvg`; `gmap(u,v)` applies it. Hands carry `class="hand"` so the loadout thumbnails can hide them. Gradients `g1`, `g2`, `gl`, `mf` live in a 0x0 defs SVG so they resolve even while `#gun` is hidden.
  - `#gun` is the positioned wrapper (classes `reload`, `swap`, `ads`, `heavy`); `#gunSvg` inside it sways and kicks; `#gunArt` gets the active weapon's art; `#flash` is moved to the muzzle by `equip()`. The tracer starts from `#flash`'s bounding box.
- Loadout: menu buttons open `#loadout` (`openLoadout(action)`), Deploy runs `host()`, `join()` or `solo()` from that tap, so the camera prompt still comes from a user gesture. The host can reopen it with "Change loadout" while waiting for the opponent. The pick is saved in localStorage `roomraid.loadout` as `{p, s}` weapon ids; default AN-94 + MSMC. Saved loadouts with the old ids are migrated on load (`LO_OLD`: kestrel to an94, talon to scarh, vipermx to msmc, mauler to r870, bulwark to lsat); any other unknown id (including the removed VANTA-7, REAPER-9, SPECTRE CQ and ARBITER) falls back to the default. Opening the loadout fetches all six kit models (for the card thumbnails); picking a kit gun starts decoding its sounds; Deploy unlocks audio and starts loading the two equipped guns' models and sounds; `go()` loads them again for the match guns (both loaders are idempotent), so a host who changes the loadout and gets an opponent before tapping Done still has the right sounds. Tapping the weapon that sits in the other slot swaps the two; after the primary is picked the secondary slot is selected. The side column (`#loInfo`) describes the last weapon tapped (`loFocus`).
- In a match: `S.guns`, `S.slot`, and `S.ammo[slot]` (each weapon keeps its own mag). `swapWeapon()` takes 400 ms, cancels a reload and blocks firing. Each slot keeps its own cooldown in `S.cool[slot]` (saved on swap out, including the recovery of a burst cut short), so the incoming gun is ready when the swap ends unless its own bolt, pump or burst recovery is still running. Swapping out and back cannot skip a cooldown. Fire input goes through `triggerDown()` and `triggerUp(fire)`; the loop drives held full auto (`shoot(now, true)`, which schedules the next shot from when this one was due rather than from the frame time, as long as it is less than one interval late, so frame timing does not pull the rpm down) and the rest of a burst (`burstStep`). The sniper aims while FIRE is held (body class `scoped` zooms `#cam` and `#fx` 1.6x about the centre, so the centre hit test stays valid) and fires on release. The shotgun hit tests 8 pellets in a circle of 9% of min(W,H), scales each by `clamp(boxH / (0.6 * innerHeight), .35, 1)`, and sends the sum as one hit. Keys for desktop testing: Space fires, R reloads, Q swaps, G throws a grenade.
- Hit test: detection boxes are mapped from video pixels to screen pixels with object-fit: cover maths (`coverMap`). `targetAt(x,y)` checks a point against boxes shrunk 12% on each side; a headshot is the top 20% of the box.
- The shooter decides hits; the victim owns its own health. Messages: `start`, `hit {dmg, head, w}`, `killed {head, w}`, `end {youWon}`. `w` is the weapon's short label `wLabel(w)` (or `GRENADE`); the victim stores the last weapon that hit it (`S.lastHitBy`) and echoes it in `killed`, so the killer's feed reads "Eliminated with SCAR-H", "Headshot with 870 MCS" or "Eliminated with GRENADE". The HUD `#wName` keeps the full name. A missing `w` falls back to the old text. Incoming `w` is cut to 24 characters and only written through textContent. A `killed` that arrives outside a running match is ignored. The host ends the match on the timer; whoever reaches the kill limit ends it on kills. If the joiner's own clock has been at 0 for 3 s and no `end` arrived (host gone, message lost), it ends the match locally from its own kills and deaths. `end()` runs once per match (`S.ended`), whichever path gets there first.
- Match generation token: `gen` is bumped by `reset()`, `end()` and `toMenu()`. In-match timers use `later(fn, ms)`, which drops the callback if `gen` changed: respawn, reload end, both swap steps, the auto reload after the last round, the grenade throw whoosh, the reload rack cue, and the bolt or pump cycle sounds (which also skip if the gun was swapped, is reloading or the player died: `cycleOk(w)`). Grenade flight, fuse and explosion and burst steps are driven by the loop from `S` (which `reset()` replaces), so they cannot leak either. `end()`, `go()` and `toMenu()` clear the grey respawn filter on `#cam`, since a dropped respawn timer no longer does. Pure UI fades (flash, feed, status) still use plain `setTimeout`.
- Solo mode: any detected person is a target with a 100 HP pool (`soloDamage`) that resets after each tag. The feed reads "Tagged with <weapon>".

### Landscape only

- The game is played sideways. In portrait, `#rotate` (z-index 1000, shown by `@media (orientation:portrait)`) covers every screen with an animated phone and "Turn your phone sideways to play". `PORTRAIT` is `matchMedia('(orientation: portrait)')`; on change into portrait during a match `onOrient()` stops firing (`S.firing=false`, burst cleared, scope dropped). Every in-match input handler (FIRE, RELOAD, SWAP, grenade, pause, keys) checks `blocked()` first.
- `wantLandscape()` runs on the Host, Join, Solo and Deploy taps. On touch devices (`pointer:coarse`) it requests fullscreen and then calls `screen.orientation.lock('landscape')`, all in try/catch. That works on Android Chrome; iOS Safari has neither, so the overlay is the fallback. Desktops are left alone.
- Layout targets: 667x375 (iPhone SE), 844x390, 932x430 and 1280x720, with safe-area insets on all sides. Headless checks confirmed no scrolling and no overlapping controls at all four.
  - Menu: two columns, title and blurb left, buttons right (`.menuCard`, `.mL`, `.mR`).
  - Loadout: 5 x 2 grid of compact cards (thumbnail, name, class, a short mag and mode line such as "30 rds · Burst 2" from `modeShort()`, four stat bars; name and text lines never wrap) beside a side column with the title, both slots, the description and Back and Deploy. Card descriptions only show when the screen is at least 900x540.
  - HUD: health bar on the left edge, FIRE bottom left, top pills centred, kill feed top right: one entry per kill, the kill line with the reward on a second, smaller green row. Rows never wrap (ellipsis instead; 12px text under 700px wide; the feed uses short labels, and headless Chrome confirmed every kill line for all ten guns and the grenade fits at 667x375), and the feed keeps at most 3 entries, or 2 when the screen is under 440px tall, so it stays above the grenade button and its badge. The gun is sized by `--gw: min(66vh, 46vw, 520px)` so it covers about 42% of the height. `#rcol` stacks grenade, SWAP and RELOAD at the right edge; its bottom is `calc(var(--gw) * .504 - 4vh)`, which lands 28% down into the gun box, where the art is empty space above the stock.

### 3D viewmodels

- Six guns (`kit:true`: an94, scarh, msmc, r870, lsat, halberd) draw as lit 3D models on `#vm`, a full-screen WebGL1 canvas with `pointer-events:none` that sits below the HUD and buttons. The renderer is adapted from the owner's kit renderer (`rr.js`) and reads only the kit's GLB layout: nodes `Body` plus `Bolt` or `Pump` (and `Magazine`), material names are hex colours, float32 positions and normals, uint16 indices, +X forward, +Y up, +Z right, metres. It is not a general glTF loader.
- Functions: `vmInit()` (lazy context and shader, returns false if WebGL is missing), `vmLoad(id)` (fetch plus `parseGLB`, cached per id with its promise), `vmGpu(m)` (buffers on demand), `vmSync()` (decides 3D or SVG for the active gun; called from `equip()`, `end()`, `toMenu()`, model load and context loss), `vmFit()` (per model and viewport), `vmDraw(now)` (called from the main loop before the tracer), `vmThumb(id)` (card thumbnail), `muzzleXY()` (tracer start).
- Pose: the kit's first-person offset (gun origin 0.214 right, 0.184 down, 0.345 ahead of the eye) with a perspective whose vanishing point sits just left of the crosshair, so the barrel points at it. Scale is `VM_SIZE` (1.1) times the viewport height, so the gun sizes with the height; `vmFit` pushes it down if its top would cover more than `VM_COVER` (44%) of the height. Measured cover in headless Chrome: about 36% for the AN-94 and 43% for the HALBERD at 667x375, 844x390, 932x430 and 1280x720.
- Animation, all computed per frame from timestamps: kick from `VM.shotAt` scaled by `kick` and `kd`; reload runs on absolute ms in time with `reload.wav` (see Gun sounds): the gun tilts in over 260 ms and holds, the `Magazine` node drops out over 40 to 260 ms and goes back in 900 to 650 ms before the reload lands (`RL_MAGIN`), the bolt racks 400 ms before it lands (`RL_RACK`), and the gun tilts back over the last 320 ms; `Bolt`/`Pump` blow back after each shot on autos and cycle over `cyc` on the HALBERD and the 870 MCS; swap dips the outgoing gun for 200 ms and raises the incoming one (SVG or 3D) over the next 200 ms; scoping lowers the gun out of view over 120 ms; idle sway, larger and slower for `heavy` (LSAT).
- `#flash3` (a div muzzle flash) is moved to the projected muzzle every frame, and `muzzleXY()` gives the tracer that point while 3D is on (the SVG `#flash` box otherwise).
- Performance: renders every frame only while something moves (kick, cycle, reload, swap, scope), otherwise at about 30 fps for the sway; device pixel ratio capped at 1.5 (and 2400 px wide); no per frame allocation in `vmDraw` (the pose is built in place in a scratch matrix with `M4i`, part offsets live in `VM_OFFS`, the projection is cached on `m.fit`); `gunKick()` skips the hidden SVG kick and its forced layout while the 3D gun is on; `webglcontextlost` hides the 3D gun (SVG shows), `webglcontextrestored` rebuilds the program and re-uploads buffers.
- Fallback: no WebGL, a failed fetch or parse, a lost context, or a model that has not loaded yet all leave `VM.on` false and the gun's SVG art shows, with no message. A failed model is dropped from the cache, so the next loadout, Deploy or match start fetches it again. A model that finishes loading mid-match takes over at once.
- Loadout cards: when a model loads, `vmThumb` renders a side profile (muzzle left, like the SVG cards) into a framebuffer at 2x, reads it back, downsamples it into a PNG data URL (`THUMB[id]`) and swaps it in for the card's SVG; `buildGrid` uses it on later builds.

### Gun sounds

- `sndLoad(id)` fetches and decodes `shot_1..3`, `reload`, `cycle` and `empty` `.wav` for a kit gun into `SND` (AudioBuffers, decoded once). It runs on a loadout pick, on Deploy (after `audio()` unlocks the context) and at match start. Each file's state is kept in `k.st`; a failed file is fetched again on the next call.
- `shotSound(w)`: kit guns play a random shot take, never the same one twice in a row (`kitShot`), with `cycle.wav` 230 ms later on the HALBERD and the 870 MCS; `reload()` plays `reload.wav` in two parts (`kitReload`): the wav is 1.6 s (mag out 0 to 0.25 s, quiet, mag in 0.7 to 1.0 s, rack 1.2 s) and reloads run 1.9 to 4.8 s, so it is split at 0.45 s; the mag out part plays at once and the rest is scheduled on the audio clock to end when the reload lands. Both parts stop if the reload is cancelled. There is no extra `cycle.wav` at the end (the wav already racks); without `reload.wav` a kit gun plays `cycle.wav` at the 3D rack instead; `dryFire()` plays `empty.wav` when the trigger is pressed on an empty mag or during a reload. If a buffer is not ready, the gun's synth sound plays instead. The other four guns are unchanged.
- Every sound, synth included, goes through `out()`: one gain into a `DynamicsCompressor`, so 1000 rpm MSMC fire does not clip. Shots are one-shot BufferSources, at most 8 overlapping tails; past that the oldest fades out over about 10 ms (`setTargetAtTime`, stop 50 ms later) instead of a hard stop, which clicked.

### Kill rewards and grenades

- Every kill goes through `scoreKill(text)`: multiplayer on the `killed` message, solo when the pool hits 0 (bullets or grenade). `killReward()` gives +1 grenade (`S.nades`, starts at 0 each match, no cap, kept through death, cleared by `reset()`) and restores full health unless the player is dead at that moment (then only the grenade). Feedback: green edge flash `#heal`, "+1 Grenade, health restored" (or "+1 Grenade") as the second row of the kill's feed entry (`killReward()` returns the text, `scoreKill` passes it to `feed(text, reward)`), and a rising two-tone `chime()`.
- `#nade` button (in `#rcol`) shows the count in `#nadeN` and is greyed (`.empty`) at 0. `throwNade()` needs a running match, a live player and at least one grenade, with a 700 ms cooldown (`NADE.cool`); several can be in flight at once (`S.live`).
- A grenade flies for 550 ms (`NADE.flight`) on the canvas from the bottom right to the crosshair in an arc, spinning and shrinking, then sits on a 700 ms fuse (`NADE.fuse`) with a blinking light, then `explode()` runs at the screen centre where the player is aiming at that moment. While scoped, `drawNade` divides positions by the 1.6x zoom so the throw still starts at the gun hand.
- Blast maths: `R = 0.24 * min(innerWidth, innerHeight)` around the screen centre. For each `screenBoxes()` rectangle, `d` is the distance from the centre to the nearest point of the box; if `d <= R` the damage is `round(120 - 75 * clamp(d / R, 0, 1))` (`blastDamage`). Only the largest value is used: multiplayer sends one `{t:'hit', dmg, head:false, w:'GRENADE'}`, solo applies it to the pool. The number floats in orange.
- Explosion visuals and feel: fireball flash, two shockwave rings, 70 debris particles (`S.blasts`, `S.debris`), a 450 ms screen shake that moves `#cam` and `#fx` with the CSS `translate` property (so it stacks on the scope's `transform: scale`), `boom()` (long low noise plus a falling sine), and `navigator.vibrate`.

## Home screen app

- `manifest.webmanifest` (display fullscreen, orientation landscape) plus `icons/` (192, 512, maskable 512, 180 apple-touch-icon) and the apple-mobile-web-app meta tags make the page installable. Opened from the home screen it runs with no browser bars, which matters on iPhone where Safari has no fullscreen API.
- `#install` on the menu tells iPhone Safari users to tap Share, then Add to Home Screen; it hides when already running standalone. On Android Chrome it turns into a tap-to-install button from `beforeinstallprompt`.
- No service worker: the game needs the network for PeerJS, MediaPipe and the model anyway.

## Constraints

- The camera needs HTTPS, opened in Safari or Chrome. It is blocked inside in-app webviews (Claude, Instagram, Messages previews) and in claude.ai artifact frames, which is why this is hosted on GitHub Pages.
- In a match, any person you hit counts as the opponent, so bystanders soak up damage.
- PeerJS public signalling and WebRTC can fail on strict office or school Wi-Fi. Mobile data usually works. A TURN server would fix it.
- Detection quality on real phones (accuracy, frame rate, battery) has not been measured. Only the UI and hit logic were tested headless, with a stubbed detector.

## Testing

Use a local HTTPS server or the live Pages URL on a phone. For headless checks, run Chrome with `--use-fake-device-for-media-stream --use-file-for-fake-video-capture=clip.y4m` and stub `vision_bundle.mjs` with a module that returns a fixed `boundingBox`. Serve the repo folder over http (not `file://`) so `assets/` loads; opened from disk, the fetches fail and every gun falls back to SVG and synth. To check the 3D gun, read pixels from `#vm` inside a `requestAnimationFrame` callback (the canvas does not preserve its drawing buffer).

## Ideas for next steps

- AR drones to shoot in solo mode when nobody else is around (anchor them with DeviceOrientation; iOS needs `requestPermission`).
- Tell the opponent apart from bystanders, for example by shirt colour or a printed marker.
- More than two players: switch to a star topology with the host relaying, or use a small WebSocket server.
- Anchor the grenade in the world (DeviceOrientation) instead of keeping it on the crosshair during the fuse.
- Hit and kill sounds with more character, and hit markers on the crosshair.

## Working rules

- Keep the code in a single static file unless there is a strong reason to add a build step. Binary assets live in `assets/`.
- `*.zip` is git-ignored: the owner's asset kit zip stays local.
- No em dashes in any copy.
- After pushing to `main`, check the live URL.
