---
title: "Words in the ASCII wallpaper are drawn as whole phrases, not single letters"
author: Redwan002117
date: 2026-12-29
branch: preview
cost: { minutes: 9, tokens: 106849 }
id: l-47782f7f
scope: repo
status: active
src: agent
touches:
  - index.html
---

## Decided
`sheet` in index.html draws whole phrases on one 4096 pixel square that repeats, and `FRAME` colours it from the picture. `camera` zooms the picture and the words together, so text stays sharp up close.
## Tried and ruled out
One letter per cell from the character strip in `letters`: Bengali, Hindi, Arabic and others need joined letters, so words came apart.
## Watch out
From far away the words alone hide a flower's shape. `fill` and the brightness steps for words in `FRAME` bring the petals back.
Petals in `petals` differ a little from each other, so a scene may only turn a flower by full turns or sway it.
