# the_kiss.js

Gustav Klimt's *The Kiss* (1907–1908), painted with text characters.

The gold leaf, the cliff of flowers, his robe of black and white blocks, her dress of coloured rings and the two faces: every bit of it is a character. No images, no video, no libraries. It's one HTML file using plain JavaScript and Canvas 2D.

**Live demo:** https://alpersahin13.github.io/ascii-art/the-kiss/

<img src="preview.png" width="420" alt="The Kiss drawn with ASCII characters">

Video (24 s, 1080×1920): [the_kiss.mp4](the_kiss.mp4)

## How it works

The picture sits on a 108 × 70 grid of characters. Shapes are placed in "painting units", 0 to 1000 across and down, so the composition reads like a sketch of the original. Seven functions paint it one layer at a time, and the panel at the bottom types out the real source of the step that is running.

| Step | What it paints | How |
|------|----------------|-----|
| `gold()` | the gold leaf background | Flakes `. , : ;` in square patches of slightly different gold. Dust drifts across and glints. |
| `meadow()` | the cliff of flowers | Grass strokes `/ | \` lean with a travelling wave. About one cell in four is a flower. |
| `aura()` | the golden bell around the lovers | A rounded shape described by its distance to the edge. Wavy `@ o ~` swirls inside, and a band of light runs across it every 8 s. |
| `robe()` | his robe | Black, white and silver blocks, packed at random without touching. The pale ones shimmer. |
| `dress()` | her dress | Clusters of red, violet and blue flowers and gold rings. The rings keep flowing outward. |
| `lovers()` | heads, hair, hands, feet | Rotated ovals: his dark curls with ivy, her copper hair with flowers, her face tipped back, her closed eyes and red lips. |
| `vines()` | the golden strands | Seven strands slip from her feet down the cliff and sway. |

After the last step nothing stops. The dust glints, the light keeps running over the gold, the rings flow and the grass sways.

## Run it

- Open `index.html` in Chrome, Edge or Safari. Click to replay.
- `index.html?t=21` freezes the frame at second 21.
- `index.html?render` turns the clock off, so you call `renderAt(seconds)` yourself (useful for recording a video frame by frame).

## Türkçe

Gustav Klimt'in *Öpücük* tablosu, tamamen metin karakterleriyle çizildi. Altın varak arka plan, çiçekli uçurum, erkeğin siyah-beyaz bloklu giysisi, kadının renkli halkalı elbisesi ve yüzler dahil her şey bir karakter. Görsel, video ya da kütüphane yok. Tek bir HTML dosyası, düz JavaScript ve Canvas 2D.

Tablo yedi adımda boyanıyor: `gold`, `meadow`, `aura`, `robe`, `dress`, `lovers` ve `vines`. Alttaki panel, o an çalışan adımın gerçek kodunu satır satır yazıyor. Çizim bitince de durmuyor: altın tozları parlıyor, altının üstünden ışık geçiyor, halkalar akıyor, çimenler sallanıyor.

`index.html` dosyasını tarayıcıda açman yeterli. Tıklayınca baştan başlar.

## Credits

*The Kiss*, Gustav Klimt, 1907–1908 (public domain). This is an ASCII re-drawing. No pixels from the painting are used.

Code: MIT License, see `LICENSE` in the repository root.
