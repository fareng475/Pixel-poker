# Pixel Poker

Texas Hold'em poker game with pixel art, 21 robot opponents, shop, missions and a built-in tutorial (rules, hand rankings, practice hands).

## Build the Android APK (GitHub)
1. Upload all files of this project to a GitHub repository (keep the `.github` folder).
2. Open the **Actions** tab and run **Build APK** (it also runs on every push).
3. When it finishes, open the run and download **PixelPoker-APK** from *Artifacts*. Unzip it and install `app-debug.apk`.

## Files
- `index.html` - the whole game
- `capacitor.config.json`, `package.json`, `copy-font.js` - Capacitor (Android) setup
- `icon-*.png` - app icon sources
- `.github/workflows/build-apk.yml` - builds the APK

## Notes
- Phone back button: goes to the previous screen (closes the app on the home screen). Uses `@capacitor/app`.
- Secret code (Settings > SECRET CODE): `234567` unlocks the hidden card backs SPADE, STAR and HEART in the Shop.
- `icon-background.png` must stay a plain pattern (no cards), because the Android adaptive icon puts `icon-foreground.png` on top of it.
