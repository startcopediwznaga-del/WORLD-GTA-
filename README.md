# World City

An original Android open-world city game prototype built as a self-contained WebView app.

## Features

- Procedural metropolitan map
- On-foot and vehicle controls
- AI traffic and pedestrians
- Three-package mission
- Day/night lighting
- Minimap and HUD
- Touch controls for phones and tablets
- No proprietary GTA files or copyrighted assets

## Build

Install Node.js and Android Studio/SDK, then run:

```sh
npm install
npx cordova platform add android
npm run build
```

The debug APK is created at `platforms/android/app/build/outputs/apk/debug/app-debug.apk`.
