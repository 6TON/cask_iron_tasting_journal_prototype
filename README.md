# Cask & Iron Mobile

A mobile-first whiskey tasting journal for Cask & Iron. It's a single static page with no build step and no dependencies.

## Features

- **Journal**: log tastings with a bottle photo, name, distillery, age and proof. Rate appearance, nose, taste and finish with flavour-family sliders (nose and taste), and swipe left on an entry to delete it (with undo).
- **Tasting notes**: a full note page for each entry, with share and edit.
- **Suggestions**: once 3 or more pours are logged, it ranks bottles from your top-rated entries by flavour family, grain (wheated or high rye) and distillery. You can search, sort and filter by flavour; the chips are ordered by what you select most. Swipe left to mark a bottle "Not for Me", and tap "Log It" to start a tasting with the details already filled in.
- **Shop**: Cask & Iron merch with size and quantity selection and a cart.

## Run it locally

Any static file server works:

```sh
cd cask-iron-mobile
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` straight from disk mostly works too, but a local server is more reliable.

## Publish with GitHub Pages

1. Create a new repository on GitHub and push these files to the `main` branch:
   ```sh
   git init
   git add .
   git commit -m "Cask & Iron mobile app"
   git branch -M main
   git remote add origin https://github.com/<your-account>/cask-iron-mobile.git
   git push -u origin main
   ```
2. In the repository, go to **Settings › Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
3. The app will be live at `https://<your-account>.github.io/cask-iron-mobile/`. On a phone, use **Add to Home Screen** to install it with the Cask & Iron icon.

## Where data is stored

The app was built as a Claude artifact. Inside Claude, entries sync to your Claude account, and Claude can read bottle labels from photos.

Hosted anywhere else, such as GitHub Pages, those Claude-only features are switched off and the app falls back to:

- **Journal entries**: saved in the browser's local storage (`ci.tastings.v1`), on that device only.
- **Hidden suggestions**: `ci.sugghide`.
- **Cart**: `ci.cart`.
- **Label reading**: off. Photos still attach to entries.

To sync across devices outside Claude, you'd need to connect a backend (for example Firebase or Supabase) where `store` saves and loads entries.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | Home-screen install settings |
| `assets/icons/` | App icon at 1024, 512, 192, 180 (Apple touch) and 32 (favicon) px |
| `word_d.png` | Header wordmark |
| `mono_d.png`, `mono_l.png` | CI monogram (dark and light themes) |
| `bottle_l.png`, `bottle_w.png` | Bottle illustrations |
| `bottle_s.png`, `bottle_ci.png` | Masks for the placeholder bottle thumbnail |

## Notes

- The suggestion catalogue (`SUGG` in `index.html`) is a 14-bottle starter list written for this mockup, with flavour hooks written from memory. Replace it with a maintained catalogue before you rely on it.
- Shop products and prices are placeholders and checkout is not connected.
- Fonts (Oswald and Barlow) load from Google Fonts.
