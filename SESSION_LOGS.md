# Session logs

## 2026-12-29 20:00 - First version

- **Asked for:** an ASCII wallpaper tool based on what is popular now.
- **Made:** `index.html`, `README.md`.
- **Fixed on the way:** the preview stopped if the page opened while hidden (size 0); the rose and butterflies took 52 and 67 ms a frame, now 13 and 17; wide pictures gave the subject too few letters.
- **Checked:** all scenes, looks and movements by eye; scene loops at the seam; photo, video, and wrong files; MP4s with ffprobe and a full decode; live wallpapers and the page itself as plain files in Edge; phone width.
- **Not checked:** inside Lively Wallpaper (not installed here), on a real phone, 4K video.

## 2026-12-29 20:25 - "I love you" in many languages, flowers, camera

- **Asked for:** reels with readable text, "I love you" in all languages in the shape of flowers, with zoom or pan.
- **Added:** 187 phrases (`LOVE`), your own phrases in any script, six flowers, five camera moves, a close-up spot chosen by double-click.
- **How:** whole phrases are drawn on one repeating sheet (`sheet`), because single letters break Bengali, Hindi and Arabic. `camera` gives the zoom and the middle point.
- **Fixed on the way:** petals looked flat from far away; tulips and close-up text were too dark; black hole, candle and eye were slow with the camera on.
- **Checked:** every flower near and far, scene loops at the seam, speed at Full HD, own words in Bengali and Arabic, two MP4s, the live wallpaper in Edge.
- **Not checked:** the phrases with native speakers, Lively Wallpaper, a real phone.

## 2026-12-29 20:35 - Your message

- **Asked for:** custom messages, texts and names.
- **Before:** own words were possible, but hidden under Characters.
- **Added:** a "Your message" section at the top with names, messages, a switch for the "I love you" phrases, and a closing line in three styles. Every third phrase is the user's own when mixed.
- **Checked:** typing in the page, Bengali names, all three styles, light background, the code panel, an MP4, the live wallpaper in Edge, the loop.

## 2026-12-29 20:45 - Speed

- **Asked for:** speed control.
- **Changed:** "Loop length" is replaced by a Speed section: "Everything" (`speed`) and "Picture only" (`turns`, whole numbers so loops join).
- **Checked:** no jump in the preview when the speed changes, loops at the seam at 0, 1, 3 and 6 times, saved length of a scene at 3 times (4 s) and of a 4 s video at 2 times (2 s).
