# Free QR & Barcode Generator — static site

A small, plain static website with two free tools. No build step, no server,
no tracking, no sign-up. Everything runs in the visitor's browser — codes are
generated locally and nothing typed is stored or sent anywhere.

## Files
- `index.html` — home page with links to both tools and a "Why free?" section
- `styles.css` — shared stylesheet (dark navy header, same look as the Free US Calculators site)
- `qr-code-generator.html` — QR code generator: text/link mode plus a Wi-Fi mode (SSID, password, WPA/WEP/None) that builds the standard `WIFI:T:WPA;S:name;P:password;;` string; size selector (128/256/512 px); Download PNG button
- `barcode-generator.html` — barcode generator: Code128 (default), CODE39, and EAN13; bar width and height options; friendly validation errors; Download PNG button

## Libraries (loaded from CDN at page load)
- QR codes: qrcodejs 1.0.0 — https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js (verified HTTP 200 on 2026-11-30)
- Barcodes: JsBarcode 3.11.6 — https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js (verified HTTP 200 on 2026-11-30)

## How to publish (only after Aria approves — do NOT publish yet)
These files are local only. To put them live later, upload the folder contents
to a static host (for example a GitHub Pages repo) and open `index.html`.

## Notes
- QR download uses the canvas qrcodejs draws (with an `<img>` fallback) and
  saves it as a PNG data URL.
- Barcode download serializes the rendered SVG, draws it onto a canvas with a
  white background, and saves that as a PNG.
- Wi-Fi QR codes use the standard format phones expect. For an open network
  the type is `nopass` and no password is included. Only share a Wi-Fi QR
  code with people you trust to use your network.
