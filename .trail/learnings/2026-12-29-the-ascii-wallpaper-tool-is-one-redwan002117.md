---
title: The ASCII wallpaper tool is one plain page with no libraries
author: Redwan002117
date: 2026-12-29
branch: main
cost: { minutes: 1, tokens: 7171 }
id: l-82b8b53b
scope: repo
status: active
src: agent
touches:
  - index.html
---

## Decided
`index.html` works by double-click, so nothing is uploaded and a live wallpaper can be the same page with its picture and settings inside (`saveLive`).
The scenes in `SCENES` are subjects that were popular on Instagram on 2026-12-29.
## Tried and ruled out
Small helper functions inside the point loop of `Field.mesh`: the arrays they made cost 50 to 70 ms a frame. Written out in full it is 13 to 17 ms.
Testing `saveMp4` in headless Edge with virtual time gave no result; real time works.
## Watch out
Each scene in `SCENES` must look the same at phase 0 and 1, or the loop jumps.
