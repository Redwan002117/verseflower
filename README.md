<p align="center"><img src="icon.svg" width="96" alt=""></p>

<h1 align="center">Verseflower</h1>

<p align="center">Wallpapers made of letters, your names and your messages.</p>

<p align="center"><img src="samples/scenes.png" width="100%" alt="A rose, a black hole, a jellyfish, koi, butterflies, a heart, a tree, a candle and an eye, all drawn with letters"></p>

A flower that opens in "I love you" in 187 languages, a photo drawn with characters, a black hole that turns behind your
desktop icons. Verseflower makes pictures, videos and live wallpapers from them. It is one page with no account and no
libraries, and photos and videos stay on your computer.

## Start

Download [`index.html`](https://github.com/Redwan002117/verseflower/raw/main/index.html) (save it with Ctrl+S) and open it in Edge or Chrome.
Nothing to install.

## What it can do

- **Three kinds:** Still (one picture), Animated (a loop), Interactive (also reacts to the mouse or a finger).
- **Surprise me** makes a new mix; **Undo** takes back the last steps; **Start over** clears everything. Settings are remembered on this computer, but not your photo or video.
- **Picture:** a photo, a video, or one of 24 drawings: flowers, love, nature, space and more. "Your name" draws the names you type.
- **Message:** names and messages fill the picture, alone or mixed with "I love you" in 187 languages and dialects. A closing line appears below when the camera is out. The phrases are in `LOVE`; check one with a speaker before you rely on it.
- **Flowers** can stand in full bloom, open and close, grow from the ground and open, breathe, or shed petals.
- **Style:** 15 looks. Fine-tune has the characters (your own too), colors, light and timing.
- **Motion:** 28 motions, up to three together. Drawings loop without a jump; a video does only if it was made to.
- **Camera:** 20 moves in 3D, from a plain zoom to a trailer with several shots. **Remix the shots** edits a new sequence each time, and can show a different drawing in each shot. Seven views, such as from below or from the side.
- **Reaction:** 8 ways to react, and a click sends out a wave.
- **Save** a picture (PNG, up to 8K), a video (MP4, 30, 60 or 120 frames a second, up to 4K, no sound; the first 20 seconds of a video), or a live wallpaper.

A live wallpaper is one HTML file. In [Lively Wallpaper](https://www.rocksdanister.com/lively/), add it as a new wallpaper.

## What it needs

Edge or Chrome. Built-in graphics are enough. Without a graphics chip the browser draws on the processor; the preview and live wallpaper then use less detail, saved pictures and videos do not.

## How it works

One page, no libraries. `Field` draws a scene from `SCENES` into a texture with `SHAPE`: triangles (`mesh`), dots (`dot`) or a shader from `SHADES`. Only the part the camera sees is drawn, so close-ups stay sharp. `FRAME` turns that texture into characters or words and adds the motions; it is compiled once for each mix of settings.

`camera` returns zoom, middle point, roll, the tilt of the sheet of letters (`yaw`, `pitch`), the turn of the drawing (`orbit`, `rise`), blur and the drawing to show. `onto` is the same tilt in JavaScript as in `FRAME`; change both together. Edited cameras are lists in `EDITS` made of `SHOTS`; `remix` makes such a list from a number. `LIVES` says how far a flower has grown and opened; `SHAPE` folds the petals.

`soft.k` lowers the detail when most frames are late and raises it again when they are not. `saveMp4` encodes H.264 in the browser and `mp4` writes the file. `saveLive` saves the same page with the picture and settings inside.

Every scene, motion and camera move takes a phase from 0 to 1 and must look the same at both ends (an edited camera may cut there), so only whole numbers of turns or waves belong in there.

## Contribute

Ideas, mistakes and corrections of phrases in your language are welcome as an
[issue](https://github.com/Redwan002117/verseflower/issues) or a pull request to `preview`. For a security problem see
[SECURITY.md](SECURITY.md). Anything else: [redwan@bohuvuj.com](mailto:redwan@bohuvuj.com).

Made by [Redwan Rashid Rico](https://github.com/Redwan002117) and [Bohuvuj](https://bohuvuj.com/), with the help of
[Claude Code](https://claude.com/claude-code). [MIT licence](LICENSE).
