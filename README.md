# ASCII wallpaper maker

Open `index.html` in Edge or Chrome. Nothing to install, and photos and videos stay on this computer.

- **Three kinds:** Still (one picture), Animated (a loop), Interactive (also reacts to the mouse or a finger).
- **Surprise me** makes a new mix; **Undo** takes back the last steps; **Start over** clears everything. Settings are remembered on this computer, but not your photo or video.
- **Picture:** a photo, a video, or one of 24 drawings: flowers, love, nature, space and more. "Your name" draws the names you type.
- **Message:** names and messages fill the picture, alone or mixed with "I love you" in 187 languages and dialects. A closing line appears below when the camera is out. The phrases are in `LOVE`; check one with a speaker before you rely on it.
- **Style:** 15 looks. Fine-tune has the characters (your own too), colors, light and timing.
- **Motion:** 23 motions, up to three together, and 11 camera moves. Drawings loop without a jump; a video does only if it was made to.
- **Reaction:** 8 ways to react, and a click sends out a wave.
- **Save** a picture (PNG), a video (MP4, 30 or 60 frames a second, no sound; the first 20 seconds of a video), or a live wallpaper.

A live wallpaper is one HTML file. In [Lively Wallpaper](https://www.rocksdanister.com/lively/), add it as a new wallpaper.

## What it needs

Edge or Chrome. Built-in graphics are enough. Without a graphics chip the browser draws on the processor; the preview and live wallpaper then use less detail, saved pictures and videos do not.

## How it works

One page, no libraries. `Field` draws a scene from `SCENES` into a small texture: points (`mesh`, `dot`) or a shader from `SHADES`. `FRAME` turns that texture into characters and adds the motions. `soft.k` lowers the detail when frames are slow. `saveMp4` encodes H.264 in the browser and `mp4` writes the file. `saveLive` saves the same page with the picture and settings inside.

Every scene, motion and camera move takes a phase from 0 to 1 and must look the same at both ends, so only whole numbers of turns or waves belong in there.
