# Compass

A mobile-first compass PWA with a Qibla compass and customizable appearance.

## Features

- Live device-orientation compass when supported by the phone and browser
- 360° dial with cardinal directions and degree markings
- Qibla bearing calculated locally from the device's current location
- Manual markpoints: enter a bearing such as `165` and save it on the rotating dial
- Named, colour-coded markpoints saved on the device
- Import and export markpoints as JSON
- GPS coordinates, altitude, speed and accuracy (when provided by the device)
- On-screen bubble level using device orientation sensors
- Approximate great-circle distance to the Kaaba
- Qibla alignment indicator with optional vibration alert
- Screen-awake toggle and fullscreen mode
- Calibration guidance and expanded sensor controls
- Royal emerald, black and gold Qibla presentation
- Customizable needle colours, size and glow
- Customizable dial colour, style and degree-mark density
- Background and accent colour controls
- Dark, light and AMOLED appearance options
- Installable PWA with an offline app shell

## Files

- `index.html` — app interface, styles and application logic
- `manifest.json` — PWA metadata
- `sw.js` — offline shell caching
- `readme.md` — project information
- `icon.png` — app icon asset referenced by the HTML and manifest; add this image to the repository

## Important notes

Compass sensor support differs between devices and browsers. Some browsers require motion permission and a secure context (HTTPS). If the browser does not expose a suitable orientation sensor, live compass readings will not be available.

Qibla bearing is calculated as the initial great-circle bearing from the granted device location to the Kaaba in Makkah. A compass sensor provides magnetic/orientation data and can be affected by nearby magnets, metal, phone cases, and calibration. Treat readings as guidance, not as a certified navigation instrument.

Location is requested only after the user taps **Calculate Qibla**. The calculation happens locally in the browser; this app does not send location to a server.

## Deployment

Enable GitHub Pages for the repository's `main` branch and root folder. Open the published HTTPS site on a phone, allow motion/orientation access if prompted, and grant location permission when calculating Qibla.