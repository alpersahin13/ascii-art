# starry_night.js

Van Gogh's *The Starry Night* (1889), painted with text characters.

Every brush stroke is a character: the swirling sky, the stars, the moon, the hills, the village and the cypress. No images, no video, no libraries. It's one HTML file using plain JavaScript and Canvas 2D.

**Live demo:** https://alpersahin13.github.io/ascii-art/starry-night/

<img src="preview.png" width="420" alt="The Starry Night drawn with ASCII characters">

Video (23 s, 1080×1920): [starry_night.mp4](starry_night.mp4)

## How it works

The picture sits on a 90 × 56 grid of characters. Seven functions paint it one layer at a time, and the panel at the bottom types out the real source of the step that is running.

| Step | What it paints | How |
|------|----------------|-----|
| `sky()` | the wind | A wavy stream function. Each stroke is `- / \ |`, slanted along the contour lines, and its colour comes from the band it sits in. |
| `swirl()` | the two whirlpools | Spiral bands: `radius * 1.5 + angle / 2π`, turning slowly over time. |
| `stars()` | 9 stars and the sparks | Concentric halos. The strokes follow each ring and the star twinkles. |
| `moon()` | the crescent | One disc minus another, inside a wide orange halo. |
| `hills()` | the hills | Strokes follow the slope of the ridge line and fade into waves lower down. |
| `village()` | the houses and the church | The windows blink on and off. The steeple goes up last. |
| `cypress()` | the cypress | Two flame shapes made of `( ) |` that sway in the wind. |

After the last step nothing stops. The swirls keep turning, the stars twinkle, the windows blink and the cypress keeps swaying.

## Run it

- Open `index.html` in Chrome, Edge or Safari. Click to replay.
- `index.html?t=20` freezes the frame at second 20.
- `index.html?render` turns the clock off, so you call `renderAt(seconds)` yourself (useful for recording a video frame by frame).

## Türkçe

Van Gogh'un *Yıldızlı Gece* tablosu, tamamen metin karakterleriyle çizildi. Gökyüzündeki girdaplar, yıldızlar, ay, tepeler, köy ve servi ağacı dahil her fırça darbesi bir karakter. Görsel, video ya da kütüphane yok. Tek bir HTML dosyası, düz JavaScript ve Canvas 2D.

Tablo yedi adımda boyanıyor: `sky`, `swirl`, `stars`, `moon`, `hills`, `village` ve `cypress`. Alttaki panel, o an çalışan adımın gerçek kodunu satır satır yazıyor. Çizim bitince de durmuyor: girdaplar dönüyor, yıldızlar parlıyor, pencereler yanıp sönüyor.

`index.html` dosyasını tarayıcıda açman yeterli. Tıklayınca baştan başlar.

## Credits

*The Starry Night*, Vincent van Gogh, 1889 (public domain). This is an ASCII re-drawing. No pixels from the painting are used.

Code: MIT License, see `LICENSE`.
