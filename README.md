# CurioStack website

Static website for CurioStack, an iOS app, at https://curiostack.moonlitcode.com.

- `index.html`, `privacy.html` and `contact.html` are the pages; `styles.css` is shared and `site.js` only draws the
  header line on scroll.
- The look follows the app: paper `#F5EDD9`, black 3 px outlines, cards in yellow, coral, sky, lilac and mint,
  rounded black type. Always light, like the app.
- `images/` holds the app icon at 256, 180 and 32 px; `images/app/` contains the deck and reader screenshots as AVIF with PNG fallbacks.
- The hero shows the official App Store badge linking to https://apps.apple.com/app/id6840333651, and the
  `apple-itunes-app` meta tag lets Safari on iPhone offer the app in a Smart App Banner.
- No cookies, analytics or web fonts.

## Run locally

Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

## Regenerating device images

The home page uses real app captures inside Apple’s official iPhone 17 Pro Max Silver and Deep Blue bezels. `tools/frame-screenshot.swift` masks each capture to the bezel’s actual transparent display opening before overlaying the untouched hardware.

Run on macOS with Swift and the original full-size Apple PNG bezel:

```sh
swift tools/frame-screenshot.swift screenshot.png bezel.png 640 1306 images/app/deck
```

This produces both PNG and AVIF without copying screenshot metadata. Keep output dimensions even for transparent AVIF compatibility. Repeat with the reading-view capture and `images/app/reader`. Apple product artwork is subject to the [Apple Design Resources licence](https://developer.apple.com/design/resources/).
