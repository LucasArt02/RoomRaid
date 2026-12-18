# Room Raid

AR laser tag in the mobile browser. The phone's rear camera is the map: aim the crosshair at a real person and shoot. Two phones play a match over a 4-letter room code.

Live: https://lucasart02.github.io/RoomRaid/ (GitHub Pages from `main`, root). Every push to `main` redeploys in a minute or two.

## Origin

Recreated from an Instagram reel of an AR shooter: camera passthrough with a cyan tint, a blue rifle in the bottom right, a vertical health bar on the left, pause and timer at the top, a round fire button under the left thumb, floating damage numbers (normal around 39, headshots around 91), a red screen-edge flash when you get hit, a weapon select screen, and players chasing each other around a real office. All code and art here is original; nothing was copied from that game.

## Stack

- One file: `index.html` (HTML, CSS and an ES module script). No build step.
- Person detection: MediaPipe Tasks Vision 0.10.14 `ObjectDetector` with `efficientdet_lite0` (float16), `categoryAllowlist: ['person']`, GPU delegate falling back to CPU. Loaded from cdn.jsdelivr.net, model from storage.googleapis.com. Runs about every 66 ms.
- Multiplayer: PeerJS 1.5.4 (cdnjs) over WebRTC data channels, using the free public PeerJS signalling server. Host peer id is `roomraid-v1-<CODE>`.
- Font: Chakra Petch (Google Fonts). Gun is an inline SVG. Sounds are synthesised with WebAudio, so there are no audio files.

## How it works

- `CFG` at the top of the module holds the tuning: match length 180 s, 5 kills to win, 30-round mag, 600 rpm, 1.6 s reload, 28 to 40 damage, 2.3x headshot multiplier, 3 s respawn, 2.5 s spawn protection.
- Hit test: detection boxes are mapped from video pixels to screen pixels with object-fit: cover maths (`coverMap`). A shot hits if the screen centre is inside a box shrunk 12% on each side. A headshot is the top 20% of the box.
- The shooter decides hits; the victim owns its own health. Messages: `start`, `hit {dmg, head}`, `killed {head}`, `end {youWon}`. The host ends the match on the timer; whoever reaches the kill limit ends it on kills.
- Solo mode: any detected person is a target with a 100 HP pool that resets after each tag.

## Constraints

- The camera needs HTTPS, opened in Safari or Chrome. It is blocked inside in-app webviews (Claude, Instagram, Messages previews) and in claude.ai artifact frames, which is why this is hosted on GitHub Pages.
- In a match, any person you hit counts as the opponent, so bystanders soak up damage.
- PeerJS public signalling and WebRTC can fail on strict office or school Wi-Fi. Mobile data usually works. A TURN server would fix it.
- Detection quality on real phones (accuracy, frame rate, battery) has not been measured. Only the UI and hit logic were tested headless, with a stubbed detector.

## Testing

Use a local HTTPS server or the live Pages URL on a phone. For headless checks, run Chrome with `--use-fake-device-for-media-stream --use-file-for-fake-video-capture=clip.y4m` and stub `vision_bundle.mjs` with a module that returns a fixed `boundingBox`.

## Ideas for next steps

- AR drones to shoot in solo mode when nobody else is around (anchor them with DeviceOrientation; iOS needs `requestPermission`).
- Tell the opponent apart from bystanders, for example by shirt colour or a printed marker.
- Weapon select screen (rifle, shotgun, sniper) like the reel.
- More than two players: switch to a star topology with the host relaying, or use a small WebSocket server.
- Installable PWA with a manifest and icons, plus a landscape lock hint.
- Hit and kill sounds with more character, and hit markers on the crosshair.

## Working rules

- Keep it a single static file unless there is a strong reason to add a build step.
- No em dashes in any copy.
- After pushing to `main`, check the live URL.
