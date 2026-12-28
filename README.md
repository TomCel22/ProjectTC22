# ProjectTC22

A customized fork of [ArabPixel/WebKitty](https://github.com) — a modular, lightweight WebKit-based PS4 exploit host.

## Features
- **Firmware Auto-Detection:** Automatically detects the console type and supported firmware version.
- **Offline Caching:** Caches only the files required for your specific firmware version.
- **Custom Themes & Layouts:** Includes customized UI styling, layouts, and theme presets.
- **Payload Support:** Supports GoldHEN, HEN, nexHEN, and custom payloads via local or remote hosting.

## Usage
1. Open the PS4 web browser.
2. Navigate to: `https://github.io` *(or `https://github.io` if hosted on your root repository)*.
3. Wait for the offline cache to complete, then select your desired HEN flavor or payload.

## Local Preview
To test UI changes locally before pushing to GitHub Pages:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

## Credits & License
- **Original Project:** Based on [WebKitty](https://github.com) by **ArabPixel** and all original exploit/payload contributors (`abc`, `sleirsgoevy`, `TheFlow`, `Al-Azif`, `Flatz`, `ufm42`, `Feyzee61`, and others).
- **License:** Distributed under the **AGPL-3.0-or-later** license, matching the upstream repository.
