# ALTMASH AI Room Designer

A mobile-first interactive 3D room design studio with multilingual voice commands.

## Features
- Real-time 3D bedroom scene powered by Three.js.
- Orbit, zoom and tap-to-select 3D objects.
- Add bed, sofa, wardrobe, TV, plant, lamp, table and AC.
- Change wall, floor, ceiling and object colours.
- Scale, rotate and reposition selected furniture.
- Hindi speech recognition (browser support required); typed commands in Hindi, English and Urdu-friendly wording.
- Save designs locally and export a PNG render.
- Installable PWA with offline app shell.
- Capacitor configuration for Android packaging.

## Run locally
```bash
npm install
npm run dev
```
Open the printed local URL. For production: `npm run build`.

## Android
Install Android Studio + Android SDK, then:
```bash
npm install
npx cap add android
npm run build
npx cap sync android
npx cap open android
```
A generated Android project is not committed until the Android SDK workflow is configured.

## Important current limitations
- The included AI assistant is a local command interpreter, not a connected generative AI model. No API key is bundled in the client.
- Browser speech recognition support and languages depend on the device/browser. Current microphone recognition is configured for Hindi; typed commands accept common Hindi/English/Urdu terms.
- Furniture is procedural placeholder geometry; replace or extend with licensed GLB assets for production-grade realism.
- Save data is currently stored in the browser/device local storage. Cloud sync and user accounts are not implemented.

## Roadmap
1. Expand multilingual intent parsing and command confirmation.
2. Add secure server-side AI provider integration.
3. Add GLB furniture/material library and accurate room dimensions.
4. Add undo/redo, object grouping, doors/windows editing and measurements.
5. Add Android build automation and device testing.
6. Add cloud projects, sharing and export formats.

## Security
Never put AI provider API keys in frontend files or GitHub commits. Use a backend secret store.
