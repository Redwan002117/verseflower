# ASCII wallpaper maker

Open `index.html` in Edge or Chrome. Nothing to install, and photos and videos stay on this computer.

- **Start from** a photo, a video, or one of 15 drawn scenes. Flowers: rose, sunflower, tulips, lily, cherry blossom, lotus, daisies.
- **Your message:** names and messages fill the picture, alone or mixed with "I love you" in 187 languages and dialects. A closing line appears below when the camera is out. Any script works. The phrases are in `LOVE`; check one with a speaker before you rely on it.
- **Camera:** still, zoom out, pan then zoom out, zoom in, drift close up. Double-click the preview to choose the close-up spot.
- **Looks:** full color, words and names, ice glow, white on black, terminal, blocks, halftone on paper, outlines.
- **Movement:** still, shimmer, wave, code rain, appear, glitch, breathe, light sweep. Scene loops join without a jump; a video joins only if it was made to.
- **Speed:** "Everything" from 0.4 to 3 times (loops of 30 to 4 seconds; also speeds up your own video). "Picture only" runs the picture and its movement up to 6 times per loop, or holds it still, without changing the camera.
- **Save** a picture (PNG), a video (MP4, 30 frames a second, no sound; the first 20 seconds of a video), or a live wallpaper.

A live wallpaper is one HTML file. In [Lively Wallpaper](https://www.rocksdanister.com/lively/), add it as a new wallpaper.

## How it works

One page, no libraries. A scene is drawn small on the processor (`SCENES`), then `FRAME`, a WebGL shader, turns it into characters. `saveMp4` encodes H.264 in the browser and `mp4` writes the file. `saveLive` saves the same page with the picture and settings inside.

Every scene takes a phase from 0 to 1 and must look the same at both ends, so only whole numbers of turns or waves belong in there.
