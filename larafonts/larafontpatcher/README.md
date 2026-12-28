# larafontpatcher

A web-based tool for patching iOS fonts, alongside a simple respring utility.

Originally created by [neonmodder123](https://github.com/neonmodder123).  
Forked and maintained by [yash-ktrl](https://github.com/yash-ktrl).

## Tools

### Web lara Font Patcher
A browser-based port of the iOS font patching script. It uses [PyScript](https://pyscript.net/) and `fontTools` to run Python in the browser via WebAssembly.

**Features:**
* **TTF & TTC Support**: Patch single TrueType fonts (`.ttf`) or specific faces within TrueType Collections (`.ttc`).
* **Live Preview**: Browser-rendered preview of the font prior to patching.
* **Uniform Font Scaling**: Adjust the font size via a UPM (Units Per Em) multiplier while maintaining the iOS-required 2048 UPM format.
* **Emoji Mode**: Preserves color bitmap tables (`sbix`, `CBDT`, `CBLC`, `COLR`, `CPAL`, `meta`) for patching fonts like `AppleColorEmoji.ttc`.
* **Local Processing**: Font parsing and repackaging occurs client-side; no files are uploaded to a server.

### Instant Respring
A utility that forces an iOS device to respring by intentionally exhausting WebKit resources using CSS 3D transforms and JavaScript loops.

## Usage

The tools are hosted on GitHub Pages:
* [Web lara Font Patcher](https://yash-ktrl.github.io/larafontpatcher/)
* [Instant Respring](https://yash-ktrl.github.io/respring)

## Local Development

These are static files. To run locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/yash-ktrl/larafontpatcher.git
   cd larafontpatcher
   ```
2. Start a local server:
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in a browser.

## Credits

* **[neonmodder123](https://github.com/neonmodder123)** - Original HTML port and UI.
* **jay20154068** - Font patching logic inspiration.
* **tabemaru** - `.ttc` patching implementation.

## License

[MIT License](LICENSE)
