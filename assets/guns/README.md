# Gun assets

One folder per weapon, named after the weapon's `id` in the `WEAPONS` table in `index.html`. The models and sounds here come from the owner's asset kit (procedurally built stylised models and synthesised sounds).

```
assets/guns/<id>/
  model.glb    3D viewmodel
  shot_1.wav   three shot takes, one picked at random per shot (never the same twice in a row)
  shot_2.wav
  shot_3.wav
  reload.wav   played when a reload starts (stopped if the reload is cancelled)
  cycle.wav    bolt or pump cycle: after each shot for guns with `cyc`, and when a reload lands
  empty.wav    trigger pressed on an empty mag or during a reload
```

Current folders: `an94`, `scarh`, `msmc`, `r870`, `lsat`, `halberd` (the kit's bolt-action sniper model, shown as HALBERD .50).

## model.glb layout

The renderer is not a general glTF loader. It expects the kit exporter's layout:

- Binary glTF 2.0 with one JSON chunk and one BIN chunk.
- Nodes named `Body`, plus `Bolt` or `Pump`, plus `Magazine` if the gun has a detachable mag. Each node has one mesh; node translation is applied, rotation and scale are not.
- Each primitive has `POSITION` and `NORMAL` (float32 VEC3) and uint16 indices (uint32 is accepted and converted), at most 65535 vertices per node.
- Material names are the colour as six hex digits, for example `151b22`. Colours with green above 0.88 and blue above 0.85 are drawn unlit (glowing accents).
- Axes: +X forward (the muzzle is the front face of `Body`), +Y up, +Z right. Units are metres, grip near the origin, stock toward -X.

## Adding a gun

1. Add `assets/guns/<id>/` with the files above.
2. In `WEAPONS`, give the entry that `id`, `kit:true`, and `cyc:[startMs, lengthMs]` if it has a manual bolt or pump (the HALBERD uses `[230,560]`, the 870 MCS `[230,420]`).
3. Keep its `art()` SVG and `snd` synth layers: they are the fallback when WebGL, the model or the sounds are not available.
