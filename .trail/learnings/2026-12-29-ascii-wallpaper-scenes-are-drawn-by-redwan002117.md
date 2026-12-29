---
title: "ASCII wallpaper scenes are drawn by the graphics chip, with less detail on slow computers"
author: Redwan002117
date: 2026-12-29
branch: preview
cost: { minutes: 18, tokens: 379302 }
id: l-aa5453aa
scope: repo
status: active
replaces: l-82b8b53b
src: agent
touches:
  - index.html
---

## Decided
`index.html` works by double-click with no libraries, so nothing is uploaded and a live wallpaper can be the same page with its picture and settings inside (`saveLive`).
`Field` draws the scenes in `SCENES` with WebGL points or a shader from `SHADES`. Built-in graphics are enough. Without a graphics chip Edge draws on the processor, so `soft.k` starts at half detail there and drops further when frames are slow. Saved files always use full detail.
## Tried and ruled out
Placing every point in JavaScript: 10 to 40 ms a frame at 1920 x 1080, even with the loop written out in full. WebGL points take 10 to 14 ms with more detail.
Asking WebCodecs for hardware encoding: no real gain, because encoding itself takes about 30 ms a frame here.
Testing `saveMp4` in headless Edge with virtual time gave no result; real time works.
## Watch out
Each scene, motion and camera move must look the same at phase 0 and 1, or the loop jumps. Noise in `SHADES` repeats after a whole number of cells for the same reason.
Edge on the processor only is tested with `--use-angle=swiftshader --enable-unsafe-swiftshader`.
