## Clean Steam Keys

A single page that pulls the Steam keys out of any text. Paste a list of keys with game names, numbering or
other text around them, and get back only the keys, one per line.

It runs at [chescos.me/js-clean-steam-keys](https://www.chescos.me/js-clean-steam-keys/).

## Usage

1. Paste the text into the text field.
2. Click "Submit".
3. The text field now holds the keys, one per line.

A key is recognized as three blocks of capital letters and digits that are joined by hyphens, such as
`AAAAA-BBBBB-CCCCC`. Everything else is dropped. Nothing is sent anywhere, the page works in the browser alone.

## Development

The whole tool is `index.html`, without dependencies or a build step. Open the file in a browser to try a change.

## Deployment

GitHub Pages serves the `master` branch, so every push to `master` is live a minute later.
