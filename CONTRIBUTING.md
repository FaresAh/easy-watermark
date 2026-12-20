# Contributing

Thanks for helping improve this tool. Bug reports, translations and small improvements are all welcome.

## Ground rules

- **Documents never leave the user's device.** Changes that upload, log or send a user's file or its content anywhere will not be accepted.
- **Keep it simple.** The app is a single `index.html` file with no build step. Please avoid adding frameworks or dependencies.
- **Be careful with external resources.** Any new script or font must be pinned to an exact version and justified in the pull request.

## Reporting a bug

Open an issue and include:

- what you did, what you expected and what happened
- the browser and device you used
- the type of file (PDF or image) and roughly its size, **without sharing the file itself if it contains personal data**

For security problems, do not open a public issue. See [SECURITY.md](SECURITY.md).

## Proposing a change

1. Fork the repository and create a branch.
2. Make your change in `index.html`.
3. Test it (see the checklist below).
4. Open a pull request that explains what changed and why.

Small, focused pull requests are easier to review than large ones.

## Testing checklist

Open the page in a browser and check:

- an image (JPG or PNG) and a multipage PDF both load, and the page navigation works
- the preview and the downloaded JPG and PDF look the same
- the "Stronger protection" option on and off
- at least two languages, including Arabic (right-to-left)
- light and dark mode, and a narrow mobile screen
- an invalid file (for example a text file) shows a clear message

## Adding or fixing a translation

Translations live in the `T` object in `index.html`. Copy an existing language block, keep the keys unchanged and translate the values. See the README for the full steps. Native-speaker corrections are especially welcome, in particular for the watermark sentence (`lab` and `defm`).

## License

By contributing, you agree that your contribution is released under the project's [MIT license](LICENSE).
