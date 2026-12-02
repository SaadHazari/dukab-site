# DuCore website (ducore.ae)

One static page. No build step. GitHub Pages serves it as is.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: HTML, CSS (in `<style>`) and JS (at the bottom) |
| `assets/mark.svg` | Logo mark. Its inner fill is navy `#05163B`, so use it on navy only |
| `assets/favicon-64.png`, `assets/apple-touch-icon.png` | Browser and phone icons |
| `assets/img/*.webp` | Photos at several widths. The browser picks the right size |
| `assets/img/*.jpg` | One JPG per photo, for old browsers |
| `assets/img/og-ducore.jpg` | Preview image for WhatsApp, LinkedIn and others (1200 × 630) |
| `CNAME` | Custom domain for GitHub Pages. Do not delete |

## Design rules

- Colours: navy `#05163B`, deep navy `#020B22`, signal orange `#FF6A00`, amber `#FF9100`, steel `#EEF1F5`.
- Text on the orange button is navy, not white. White on orange fails contrast.
- Fonts: Manrope (headings), IBM Plex Sans (body), IBM Plex Sans Arabic (Arabic name). From Google Fonts.
- Spacing and type use the LiftKit golden-ratio scale (factor 1.618). The values are CSS variables at the top of the `<style>` block (`--s-*` and `--fs-*`). Use these. Do not type raw pixel values.
- The five-colour stripe under the hero is the IEC cable core colours: brown, black, grey, blue, green-yellow.

## How the quote form works

There is no server. When someone presses:

- **Email my request**: their email app opens a new email to `info@ducore.ae`. The form details are already in the email. They attach the BOQ file there.
- **Send on WhatsApp**: WhatsApp opens a chat with +971 54 576 6707. The form details are already typed in.

To change the email or number, edit `WA_NUMBER` and `EMAIL` at the top of the `<script>`. Also change them in the HTML (search for `info@ducore.ae` and `971545766707`).

To use a form service later (for example Formspree), replace the `submit` handler in the script with a `fetch` POST to that service.

## Swap a photo

1. Export the new photo at full size.
2. Make WebP files at the same widths as the old ones (for example 700, 1100 and 1600 px for product photos).
3. Keep the same file names, or update the `srcset` in `index.html`.
4. Update the `alt` text so it describes the new photo.

## Product tabs

Each tab is a `<button role="tab">` paired with a `<div role="tabpanel">`. To add a fourth line, copy one button and one panel, then give them new matching `id`s. Arrow keys move between tabs.

The "Get a price" buttons have `data-line="..."`. That text must match an `<option>` in the "Product line" dropdown. It fills in the dropdown when clicked.

## Check before you publish

- Open the page on a phone. Check the menu button and the form.
- Press Tab through the page. Every link and button should show an amber or navy outline.
- `info@ducore.ae` must be live in Zoho, or the email button sends to nowhere.
