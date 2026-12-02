# Product plan and completion checklist

## Implemented in the first MVP
- [x] Responsive mobile-first studio UI
- [x] Three.js room with floor, walls, ceiling and window
- [x] Procedural bed, wardrobe and lamp starter scene
- [x] Add bed, sofa, wardrobe, TV, plant, lamp, table and AC
- [x] Select furniture parts and edit colour, scale, position and rotation
- [x] Wall, floor and ceiling colour controls
- [x] Orbit camera, zoom, reset camera and fullscreen
- [x] Local save/restore and PNG export
- [x] Typed command interpreter with common Hindi/English/Urdu words
- [x] Browser speech recognition hook (Hindi locale)
- [x] PWA manifest, service worker and app icon
- [x] Capacitor app configuration
- [x] CI build and Pages deployment workflows

## Not yet production complete
- [ ] Generative AI provider integration through a secure backend
- [ ] Robust full Hindi, English and Urdu speech recognition and language picker
- [ ] Confirmation/undo for destructive AI actions
- [ ] Proper GLB furniture assets, textures and material catalogue
- [ ] Exact room dimension editor, doors/windows placement and snapping
- [ ] Multi-select, grouping, duplicate, undo/redo
- [ ] Cloud accounts and project sync
- [ ] Automated Android APK/AAB build and signed release
- [ ] Real-device performance, accessibility and cross-browser QA

## Architecture
- Client: Vite + Three.js, mobile-first PWA.
- Android wrapper: Capacitor 7.
- AI: future server-side API; never expose provider keys in client code.
- Persistence: localStorage MVP; future database/cloud sync.
- CI: GitHub Actions build artifact and Pages deployment.

## Current MVP command examples
- "blue wall karo", "दीवार सफेद करो", "bed add karo", "sofa lagao"
- Select a 3D object, then use colour/size/move/rotate controls.
- Save stores the scene locally on the same browser/device.
