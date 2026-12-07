# xmas_tree.js 🎄

**There's not a single image in this Christmas tree.**

The branches, the lights, the ornaments, the presents, the snow, even the year in the sky: every bit of it is a text character drawn on a canvas. While the scene builds itself, the panel at the bottom types out the real source code of the step that is running.

One HTML file. Plain JavaScript and Canvas 2D. No images, no libraries, no build step.

<p align="center">
  <img src="media/preview.gif" width="320" alt="An ASCII Christmas tree grows out of the snow, lights up, and snowflakes spell 2027 in the sky">
</p>

**▶ Live demo: https://alpersahin13.github.io/ascii-art/xmas-tree/**
(full-quality video: [media/ascii-xmas-tree.mp4](media/ascii-xmas-tree.mp4))

---

## Send someone their own tree

You don't need to touch the code. Add `year` and `msg` to the link and send it:

```
https://alpersahin13.github.io/ascii-art/xmas-tree/?year=2027&msg=happy%20new%20year,%20Ada!
```

| Parameter | What it does | Example |
|-----------|--------------|---------|
| `year` | The text the snowflakes spell in the sky (up to 4 characters) | `?year=2028` |
| `msg` | The line typed at the very end (up to 48 characters) | `?msg=mutlu%20yıllar%20anne!` |
| `t` | Freezes the scene at a given second | `?t=18` |

Use `%20` for spaces. Click the tree to replay it.

## Run it locally

Download `index.html` and open it in Chrome, Edge, Firefox or Safari. That's it.

```bash
git clone https://github.com/alpersahin13/ascii-art.git
cd ascii-art/xmas-tree
start index.html        # Windows  (macOS: open index.html)
```

## How it works

The screen is a grid of 90 × 56 characters. Every frame, the grid is cleared and rebuilt from scratch by calling six "step" functions, each one given the time since it started:

| Time | Step | What happens |
|------|------|--------------|
| 0.4 s | `trunk()` | A stem grows out of the snow up to the tip |
| 1.8 s | `branches()` | Rows open out from the stem, bottom row first, using `/ \ ^ # % = +` |
| 6.2 s | `garland()` | A spiral string of lights (`o`) switches on, one bulb after another |
| 9.0 s | `ornaments()` | Baubles (`O`, `@`) drop from the sky and bounce onto the branches; presents pop up |
| 11.2 s | `star()` | The star falls onto the tip and its rays start to pulse |
| 12.8 s | `wish()` | Some snowflakes stop falling and fly into place to spell the year |

A few tricks make plain text look like a lit scene:

- **Glow:** bright characters are copied to a second canvas, blurred twice and added back on top (`globalCompositeOperation = 'lighter'`).
- **Light spill:** every bulb, bauble and the star tints the characters around it, so the branches pick up their colours.
- **The year:** `2027` is drawn once into a hidden canvas; each character cell that falls on the text is assigned one of the snowflakes as its target.
- **The code panel:** the script reads its own source (`document.getElementById('main').textContent`), finds each step function with `fn.toString()`, highlights it with a small regex lexer, and types it out in sync with the animation. The line numbers are the real line numbers in `index.html`.
- **No randomness between runs:** a seeded random generator and a hash function make every playback identical, which is what lets `?t=` freeze any exact frame.

## Make your own tree

All the knobs are near the top of `index.html`:

| Change this | To get |
|-------------|--------|
| `YEAR_TEXT`, `MESSAGE` | A different default year and closing line |
| `TIERS` | A different tree shape. Each tier is `[topRow, bottomRow, topHalfWidth, bottomHalfWidth]`; add, remove or widen tiers |
| `BULB` | Light colours (RGB, values above 1 glow) |
| `COL` inside `BAUBLES` | Bauble colours; change `14` to get more or fewer |
| `GIFTS` | Position, size and colour of the presents |
| `'^^#%=+'` in `branches()` | The characters the needles are made of |
| `420` in `FLAKES` | How much snow falls |

Made your own version? Tag me on Instagram: [@alpersahintech](https://www.instagram.com/alpersahintech/).

## Recording a video

`?render` stops the clock so you can render exact frames yourself, for example from a headless browser:

```js
// open index.html?render, then for each frame:
renderAt(frameNumber / 60);   // window.END is the length in seconds (19.5)
```

The video in `media/` was made this way: headless Chrome captured 1080 × 1920 frames at 60 fps and ffmpeg joined them into an MP4.

---

## Türkçe

Bu yılbaşı ağacında hiçbir görsel yok. Ağaç, ışıklar, süsler, hediyeler, kar ve gökyüzündeki yıl, hepsi ekrana çizilmiş harfler. Alttaki panel, o an çalışan adımın gerçek kodunu canlı yazıyor. Tek bir HTML dosyası, kütüphane yok.

- **Canlı demo:** https://alpersahin13.github.io/ascii-art/xmas-tree/
- **Kendi ağacını gönder:** linkin sonuna `?year=2027&msg=mutlu%20yıllar%20anne!` ekle ve gönder. Boşluk yerine `%20` yaz.
- **Kendi ağacını tasarla:** `index.html` dosyasının başındaki `TIERS` (ağacın şekli), `BULB` (ışık renkleri), `GIFTS` (hediyeler) gibi değerleri değiştir. Ayrıntılar yukarıdaki "Make your own tree" tablosunda.

## License

[MIT](LICENSE). Use it, change it, send it to your friends.
