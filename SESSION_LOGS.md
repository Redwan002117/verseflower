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

## 2026-12-29 20:55 - Three kinds, many more motions, faster drawing

- **Asked for:** more features and modes, simpler controls, more speed; and whether it works without a graphics card.
- **Cause of the slowness:** every scene point was placed in JavaScript.
- **Changed:** scenes are drawn by the graphics chip (`Field`, `SHADES`); 9 new scenes; 23 motions, up to three together; 11 camera moves; 8 mouse reactions; 7 new looks; Still, Animated and Interactive; surprise, undo, start over; remembered settings; 60 frames a second; less detail on slow computers.
- **Speed at 1920 x 1080, built-in Radeon graphics, ms a frame:** rose 26 to 14, daisies 25 to 14, butterflies 27 to 13, koi 40 to 10, with more detail than before.
- **Processor only (SwiftShader in headless Edge), frames a second:** rose 24 to 31, sunflower 46, moonlit sea 58.
- **Checked:** loops of all scenes, motions and cameras; every look and reaction by eye; undo, surprise, start over; own photo and video; MP4 at 30 and 60 with ffprobe; live wallpaper in Edge; phone width.
- **Not checked:** Lively Wallpaper itself, a real phone, touch, a computer that really has no graphics driver.

## 2026-12-29 21:25 - Sharper, faster, a 3D camera, and flowers that grow

- **Asked for:** top resolution and quality, more frames a second, better camera moves, a remix, professional shots, views and modes, flowers that bloom and grow; and what an own wallpaper engine in Rust needs (answered in the chat, nothing built).
- **Sharper:** scenes are triangles with light per pixel; only the part in view is drawn, at full resolution; new sizes up to 8K pictures and 4K videos; 120 frames a second; smaller files as a choice.
- **Faster:** the preview shows the graphics canvas directly (copying it cost 9 ms a frame), flat parts use fewer triangles, no edge smoothing in the preview.
- **Camera:** the sheet of letters and the drawing turn in 3D; 9 new long and edited moves plus Remix; 7 views; blur, flashes and motion blur between shots.
- **Flowers:** in full bloom, opening and closing, growing, breathing, falling petals, for all 7.
- **Motions:** Assemble, Reveal, Cascade, Color split, Film.
- **Fixed on the way:** detail that dropped after a hiccup never came back; the crane move jumped at the seam; "Rise" and koi close-ups showed empty space.
- **Checked:** loops of all scenes, motions, flower lives and unedited cameras by measurement; every camera on every scene for empty shots; own photo; phone width; a reel, a 60 fps remix, a 4K picture and the live wallpaper; both videos decoded in full.
- **Real running at a 1468 pixel wide preview:** built-in Radeon 56 frames a second at full detail on a 60 Hz screen. Processor only: 7 to 10 while other work used most of the processor; the same test on the version before the camera gave about the same speed.
- **Not checked:** Lively Wallpaper itself, a real phone, a 120 Hz screen.

## 2026-12-30 - Verseflower: new name, new face, ready to be public

- **Asked for:** rebrand and make it public; redwan@bohuvuj.com as the contact address.
- **Name:** Glyphbloom was chosen first, but another project with nearly the same idea has that name, so it is Verseflower.
- **Changed:** name, icon (`icon.svg`, five quotation marks as petals), light aurora look, file names, README, `LICENSE` (MIT), `SECURITY.md`. Settings saved under the old name are taken over.
- **History:** the address in all old commits was replaced; the files are the same.
- **Checked:** the whole history and the samples for private details; old settings carried over; a picture and a live wallpaper saved and opened; phone width; no request to another site.
- **Not checked again:** saving a video (its code did not change), Lively Wallpaper, a real phone.
