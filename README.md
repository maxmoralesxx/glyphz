# Nothing Glyph Custom Pack — Starter Guide

This repo includes your requested starter animations plus cinematic v2 variants:

## Core set
1. **Soft Heartbeat**
2. **Pixel Sunrise → Sun → Sunset** (~60 seconds)
3. **Alien Story** (smiles, winks, blows kisses, gets abducted)

## V2 set
1. **Soft Heartbeat v2 (cinematic)**
2. **Pixel Sunrise/Sunset v2 (dramatic)**
3. **Alien Story v2 (cinematic)**
4. **MAX MORALES text scroll**

## Important calibration note (face-down Glyph Toy use)
These files are **prototype timing maps**, not hardware-calibrated exports yet. They are designed to be edited and then calibrated on your exact device/firmware.

So: **No, they are not guaranteed calibrated yet for Glyph Toy playback when face-down**.

Use `docs/device-notes.md` to record your model, firmware, and import behavior while testing.

## Included Files
```text
packs/starter-pack/
  meta.json
  soft-heartbeat.json
  pixel-sunrise-sunset.json
  alien-story.json
  soft-heartbeat-v2-cinematic.json
  pixel-sunrise-sunset-v2-dramatic.json
  alien-story-v2-cinematic.json
  max-morales-scroll.json
```

## Animation Format (intermediate)
```json
{
  "name": "animation-name",
  "loop": true,
  "steps": [
    { "segments": [1, 0, 1, 0, 1], "duration_ms": 500 }
  ]
}
```


## New text marquee animation
- `max-morales-scroll.json` adds your name **" MAX MORALES "** as a looping 5x5 text-style marquee.
- Frame strings use `|` as row separators and binary pixels (`1` lit, `0` off).

## Quick calibration checklist
1. Import one animation into Glyph Toy.
2. Place the phone face-down and play it.
3. Note segment mapping mismatches.
4. Adjust `segments` order and `duration_ms`.
5. Repeat until behavior matches your intent.

## Publish to GitHub
```bash
git add .
git commit -m "Add v2 glyph animation variants and calibration notes"
git push -u origin work
```
