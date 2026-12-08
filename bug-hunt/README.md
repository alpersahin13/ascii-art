# bug_hunt.js

Bugs hatch out of the braces of a real-looking file and start eating the code. A mouse cursor hunts them down one by one.

Everything on screen is a text character: the editor, the code, the bugs, the cursor, the splats. No images, no video, no libraries. It's one HTML file using plain JavaScript and Canvas 2D.

**Live demo:** https://alpersahin13.github.io/ascii-art/bug-hunt/

<img src="preview.png" width="420" alt="ASCII bugs eating a JavaScript file while a cursor hunts them">

Video (24.5 s, 1080×1920): [bug_hunt.mp4](bug_hunt.mp4)

## What happens

1. `cart.js` opens in an editor. The status bar says **PASS 12/12**.
2. Five bugs crack out of `{` braces, each a different species with its own walk: a beetle, a stop-and-go ant, a spider that drops in on a thread, a buzzing fly and a centipede. Every character they walk over turns into garbage, and the tests start failing.
3. A cursor comes in and hunts them. It moves like a hand on a mouse: it overshoots, it trembles a little, and once it misses ("missed by one").
4. Each squashed bug gives back the code it ate, in a green wave from the splat, and says what it was: `typo`, `off-by-one`, `undefined is not a function`, `NaN !== NaN`.
5. Fixing the race condition (the centipede) splits it in two: two new bugs. One half is a deadlock that keeps getting stuck, the other a heisenbug that fades out whenever the cursor looks at it.
6. The cursor clicks **run tests**: 12/12, a green wave, "ship it." Then a ladybug crawls out.
7. The cursor misses it. Misses again. So it clicks once more and the ladybug turns green: *it's not a bug, it's a feature.* Commit, and the cursor leaves.

## How it works

The hunt is simulated once when the page loads, 120 steps a second, and every frame is kept. So every run is identical, and `?t=` can jump to any second. The panel at the bottom types out the real source of the step that is running.

| Step | What it does |
|------|--------------|
| `editor()` | Opens the file. Each line slides in, coloured by its tokens. |
| `hatch()` | A brace cracks open and a bug climbs out. |
| `crawl()` | Bugs wander, bounce off the frame, panic near the cursor, and eat what they step on. |
| `chase()` | The cursor is a damped spring with a tremor, so it overshoots like a real hand. |
| `squash()` | The bug pops, and the characters it ate grow back in a wave. |
| `split()` | ...except the race condition, which splits into two new bugs. |
| `ship()` | Every test passes and a green wave rolls through the file. |
| `feature()` | Can't catch it? Then it was never a bug. |

## Run it

- Open `index.html` in Chrome, Edge or Safari. Click to replay.
- `index.html?t=12` freezes the frame at second 12.
- `index.html?render` turns the clock off, so you call `renderAt(seconds)` yourself (useful for recording a video frame by frame).

## Türkçe

Gerçekçi bir kod dosyasındaki `{` parantezlerinden böcekler çıkıyor ve kodu yemeye başlıyor. Fare imleci onları tek tek avlıyor. Editör, kod, böcekler, imleç ve patlamalar dahil ekrandaki her şey bir metin karakteri. Tek bir HTML dosyası, kütüphane yok.

Yakalanan her böcek yediği kodu geri veriyor ve ne olduğunu söylüyor: typo, off-by-one, NaN... Race condition düzeltilince iki yeni böcek çıkıyor. Biri heisenbug: imleç ona bakınca kayboluyor. Her böcek farklı bir tür ve farklı yürüyor: böcek, dur-kalk yürüyen karınca, iple inen örümcek, vızıldayan sinek ve ikiye bölünen kırkayak. Sonda testler geçiyor, ama bir uğur böceği çıkıyor. İmleç iki kez ıskalıyor, sonra pes edip onu "feature" ilan ediyor: "it's not a bug, it's a feature."

`index.html` dosyasını tarayıcıda açman yeterli. Tıklayınca baştan başlar.

Code: MIT License, see `LICENSE` in the repository root.
