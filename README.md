# YouTube Remove Right Panel

A minimal browser extension that hides the recommendations sidebar on YouTube watch pages, giving you a cleaner, distraction-free viewing experience.

## How it works

Injects a single CSS rule that sets `#secondary { display: none }` on all `youtube.com` pages. No data is collected or sent anywhere.

## Installation

### Chrome / Edge / Brave / Opera

1. Download or clone this repository.
2. Open your browser and navigate to the extensions page:
   - **Chrome**: `chrome://extensions`
   - **Edge**: `edge://extensions`
   - **Brave**: `brave://extensions`
   - **Opera**: `opera://extensions`
3. Enable **Developer mode** (toggle in the top-right corner).
4. Click **Load unpacked**.
5. Select the folder containing `manifest.json` and `content.js`.

The extension is now active. Reload any open YouTube tabs.

---

### Firefox

Firefox requires the extension to be temporarily loaded (it is not signed for the Mozilla Add-ons store).

1. Download or clone this repository.
2. Open Firefox and navigate to `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…**.
4. Select the `manifest.json` file inside the repository folder.

> **Note:** Temporarily loaded extensions are removed when Firefox restarts. For a permanent install the extension would need to be submitted to [addons.mozilla.org](https://addons.mozilla.org) or self-signed.

---

### Safari

Safari does not support unpacked Manifest V3 extensions directly. To use this extension you would need to convert it using Xcode's **Safari Web Extension Converter**:

1. Install [Xcode](https://developer.apple.com/xcode/) from the Mac App Store (not just the Command Line Tools).
2. Run the converter:
   ```bash
   xcrun safari-web-extension-converter /path/to/youtube-remove-sidebar
   ```
3. Build and run the generated Xcode project.
4. In Safari, go to **Settings → Advanced** and enable **Show features for web developers**.
5. Go to **Settings → Extensions**, find the extension, and enable it.

> **Note:** `safari-web-extension-converter` requires the full Xcode app — Command Line Tools alone are not sufficient.

---

## Files

| File | Purpose |
|------|---------|
| `manifest.json` | Extension metadata and permissions (Manifest V3) |
| `content.js` | Injects CSS to hide the `#secondary` sidebar element |

## Uninstalling

Go to your browser's extensions page, find **YouTube Remove Right Panel**, and click **Remove**.
