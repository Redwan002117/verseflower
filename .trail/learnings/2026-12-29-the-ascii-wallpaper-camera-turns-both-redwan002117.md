---
title: "The ASCII wallpaper camera turns both the sheet of letters and the drawing, and the graphics chip draws only what it sees"
author: Redwan002117
date: 2026-12-29
branch: preview
cost: { minutes: 37, tokens: 715971 }
id: l-8ae3fd4f
scope: repo
status: active
replaces: l-aa5453aa
src: agent
touches:
  - index.html
---

## Decided
`index.html` works by double-click with no libraries, so nothing is uploaded and a live wallpaper can be the same page with its picture and settings inside (`saveLive`).
`Field` draws scenes as triangles with light per pixel, or with a shader from `SHADES`, and only the part the camera sees. The preview shows the graphics canvas directly.
The camera turns two things: the flat sheet of letters (`yaw`, `pitch`) and the drawing itself (`orbit`, `rise`). Together they look like one 3D camera, and it works for photos too.
With an edited camera the flower grows only in the last shot; other cameras follow the bud (`spotOf`). Otherwise close-ups film empty ground.
`soft.k` lowers the detail when most frames are late and raises it again. Saved files always use full detail.
## Tried and ruled out
Placing every point in JavaScript: 10 to 40 ms a frame at 1920 x 1080.
Copying the graphics canvas to a 2D canvas for the preview: about 9 ms a frame.
Edge smoothing in the preview: up to half of the frame time, no visible difference behind moving letters.
Leaving out triangles by a fixed step: the rose became a polygon and the lily lost its stamens. Leave them out only where position, light and color stay the same.
Asking WebCodecs for hardware encoding: no real gain.
## Watch out
Each scene, motion and unedited camera must look the same at phase 0 and 1, or the loop jumps.
`onto` in JavaScript and the tilt in `FRAME` are the same formula. Change both.
Many statements share one line, so a `//` comment in the middle silently switches off the rest of the line.
Edge on the processor only is tested with `--use-angle=swiftshader --enable-unsafe-swiftshader`; check the processor load first, other work halves the result.
