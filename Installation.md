# Installation

Minimum versions: Chromium 120+ for Chrome, Opera, Vivaldi and Brave; Firefox 140+. Packages for each version are in `releases/<version>/<browser>`.

| Browser | Extensions page | Folder |
| --- | --- | --- |
| Chrome | `chrome://extensions` | `chrome` |
| Opera | `opera://extensions` | `opera` |
| Vivaldi | `vivaldi://extensions` | `vivaldi` |
| Brave | `brave://extensions` | `brave` |
| Firefox | `about:debugging#/runtime/this-firefox` | `firefox/manifest.json` |

## Chromium-based browsers

1. Open the extensions page and turn on **Developer mode**.
2. Click **Load unpacked** and select the browser folder (the one containing `manifest.json`; if you use the ZIP, extract it first).
3. Open the extension and set up the connection (see [Configuration](Configuration)).
4. Grant access to your Zabbix server and allow notifications in the operating system.

## Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and select `firefox/manifest.json`.

A temporary install ends when the browser restarts. A permanent install requires Mozilla signing; the bundled ZIP is not signed yet.

## Updating

Select the new folder under `releases/<version>/`, or click **Reload** on the extensions page. The saved connection and preferences are kept. Setup is independent in each browser.
