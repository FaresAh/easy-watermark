# Watermark tool

A small web page that adds a watermark to a copy of an ID or supporting document (PDF or image) before you send it to someone. The watermark states who the copy is for and the date, so it is harder to reuse for anything else.

Everything runs in the browser. Files are never uploaded to a server.

**Try it: https://faresah.github.io/easy-watermark/**

## Features

- Accepts PDF (up to 20 pages), JPG, PNG and WebP
- Text watermark with recipient or purpose and date
- Live preview with page navigation for multipage PDFs
- Adjustable size, spacing, angle, opacity and color
- "Stronger protection" option: irregular pattern and a second layer at a different angle
- Export as JPG (current page) or as a PDF (all pages)
- Interface in French, English, Spanish, German and Arabic (right-to-left supported)
- Light and dark mode, responsive layout

## Use it

Open the [live version](https://faresah.github.io/easy-watermark/), then:

1. Drop a file or choose one.
2. Enter the recipient or purpose, and check the date.
3. Adjust the look if needed and check that the document is still readable.
4. Download the result.

## Run it locally

No build step and no dependencies to install. Open `index.html` in a browser.

## Customize

Everything is in the single `index.html` file.

| To change | Look for |
|---|---|
| Watermark sentence | `lab` and `defm` entries in the `T` object, and the `label()` function |
| Drawing, jitter, second layer | the `draw()` function |
| Default sliders and color | the `<input>` elements in the HTML |
| Maximum number of PDF pages or render quality | `readPdf()` |
| Colors and theme | CSS variables on `:root` |

### Add a language

1. In the `T` object, copy one language block (for example `en:{...}`), rename it and translate the values. Keep the keys unchanged.
2. Add an `<option value="xx">Language name</option>` to the `<select id="lang">`.
3. For a right-to-left language, add its code to the check `L==='ar'` in `applyLang()`.

## Limits

- A visible watermark deters casual reuse. It cannot prevent removal by a determined person, for example with AI inpainting tools.
- The exported PDF contains images only: text is no longer selectable.
- For sensitive documents, also hide any information the recipient does not need.
- Always check the exported file before sending it.

## Privacy and external resources

Documents stay on the user's device. The page does load two things from third parties, which means their servers see the visitor's IP address:

- [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 from cdnjs (Apache-2.0 license), to read PDFs
- [Public Sans](https://fonts.google.com/specimen/Public+Sans) from Google Fonts (SIL Open Font License)

To avoid these requests, host both files in the repository and update the URLs in `index.html`.

## License

[MIT](LICENSE). The third-party components listed above keep their own licenses.
