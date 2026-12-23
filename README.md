# ASCII Translator

```text
╶─┐┌─┐┌┐╷┌─╴   ┌─┐┌─┐┌─╴┬┬
┌─┘├─┤│└┤├╴ ╶─╴├─┤└─┐│  ││
└─╴╵ ╵╵ ╵└─╴   ╵ ╵└─┘└─╴┴┴
```

A browser-based ASCII art and text studio. Write text, style it with character art, convert images to ASCII, frame messages in Unicode boxes, and encode or decode text.

```text
┌──────────────────────────────────────┐
│       ASCII TRANSLATOR // TEXT LAB   │
├──────────────────────────────────────┤
│  Text in.                            │
│  ASCII out.                          │
│  Make something with characters.     │
└──────────────────────────────────────┘
```

## Run it

No build step, package installation, or network connection is required. Open `index.html` in a modern browser.

For the best clipboard support, serve the folder locally:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Features

- Generate banners with 18 ASCII and Unicode font styles, effects, and frames.
- Convert local images into adjustable ASCII art.
- Build text boxes, dividers, progress meters, and browse a copyable character-art vault.
- Encode and decode text with common character formats.
- Use themes, saved settings, and keyboard shortcuts.

The app is a single self-contained HTML file. Its JavaScript is embedded in `index.html`; it does not depend on a separate `.js` file or external assets. Image conversion runs locally in your browser. The inline SVG favicon is self-contained; `zane-ascii.ico` is included for a Windows app shortcut.

The supplied Windows `.lnk` points to an absolute path in the attached Desktop folder, so it is intentionally not included in this portable repository.

## Screenshots

### Banner Studio

![Banner Studio generating ZAne-ASCII](screenshots/ascii-translator.png)

### Image → ASCII

![Image-to-ASCII conversion view](screenshots/image-to-ascii.png)

### Boxes & Vault

![Text-box and ASCII art vault view](screenshots/boxes-and-vault.png)

### Code & Cipher

![Text encoding and cipher tools](screenshots/codes-and-cipher.png)
