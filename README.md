# CurioStack website

Static website for CurioStack, an iOS app, at https://curiostack.lapse.se.

- `index.html`, `privacy.html` and `contact.html` are the pages; `styles.css` is shared and `site.js` only draws the
  header line on scroll.
- The look follows the app: paper `#F5EDD9`, black 3 px outlines, cards in yellow, coral, sky, lilac and mint,
  rounded black type. Always light, like the app.
- `images/` holds the app icon at 256, 180 and 32 px.
- No cookies, analytics or web fonts.

## Run locally

Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```
