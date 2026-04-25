# 💍 Love Story — A Wedding Gift Slideshow

A beautiful, responsive HTML slideshow built as a personal gift for a friend's wedding. It tells a story through photos and heartfelt captions, complete with background music, auto-play, and smooth animations.

---

## Features

- **Story-driven slides** — Opens with a personal message, walks through the groom's life (family, brothers, friends), then transitions into the couple's love story
- **Auto-play with progress bar** — Slides advance every 6 seconds with a visual progress indicator
- **Background music** — Optional ambient audio that plays on load (requires `bg.mp3`)
- **Smooth animations** — Fade transitions, subtle image zoom, and entrance animations on titles
- **Heart particles** — Floating emoji particles appear at story milestones
- **Keyboard navigation** — `←` / `→` to navigate, `Space` to play/pause
- **Dot navigation** — Click any dot to jump to a specific slide
- **Fully responsive** — Adapts gracefully to mobile (stacked layout), tablet, and desktop

---

## File Structure

```
project/
├── index.html       # Main slideshow file
├── bg.mp3           # Background music (provide your own)
├── dr.jpeg          # Slide 1 — Araf's photo
├── family.jpeg      # Slide 2 — Family photo
├── bhai.jpeg        # Slide 3 — Brothers photo
├── city.jpeg        # Slide 4 — Friends / city circle photo
├── sea.jpeg         # Slide 5 — "The day they met" photo
├── meet.jpeg        # Slide 6 — Growing together photo
├── mehedi.jpeg      # Slide 7 — Mehendi / precious moments photo
└── mar.jpeg         # Slide 8 — Wedding / forever promise photo
```

All image and audio files must be placed in the **same directory** as `index.html`.

---

## How to Use

1. **Clone or download** the project folder
2. **Add your photos** — Replace the placeholder filenames with your actual images (or rename your images to match)
3. **Add background music** — Place an MP3 file named `bg.mp3` in the same folder
4. **Open `index.html`** in any modern browser — no build step or server required
5. **Share it** — Host on GitHub Pages, Netlify, or any static file host for easy sharing via link

---

## Customization

| What to change | Where to find it |
|---|---|
| Names & captions | Edit the text inside each `<div class="slide">` block |
| Number of slides | Add or remove `<div class="slide ...">` blocks; the JS counts them automatically |
| Slide duration | Change `autoPlayDelay` in the `<script>` (default: `6000` ms) |
| Color scheme | CSS variables are inline; search for `#6b4a42` (dark rose) and `#d9a89c` (soft pink) |
| Header title | Edit the `<h1 class="header-title">` and `<p class="header-subtitle">` tags |

### Slide Layout Types

- `class="slide text-only"` — Full-bleed centered text (used for opening, transition, and closing)
- `class="slide photo-left"` — Image on the left, text on the right
- `class="slide photo-right"` — Image on the right, text on the left

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Music autoplay may be blocked by the browser until the user interacts with the page — the 🎵 button can be used to start it manually.

---

## Notes

- No external dependencies or frameworks — pure HTML, CSS, and vanilla JavaScript
- All assets are local; no internet connection required after setup

