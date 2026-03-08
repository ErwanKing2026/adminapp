# AdminPanel Android Library

This repository contains the AdminPanel Android library module, designed for easy integration into other Android projects.

## Features
- Flag picker utilities and adapters
- Asset management for country flags
- Reusable UI components (layouts, adapters)

## How to Build the AAR
1. Clone the repository:
   ```
   git clone https://github.com/ErwanKing2026/adminapp.git
   ```
2. Build the AAR:
   ```
   ./gradlew :app:assembleRelease
   ```
3. Find the AAR in:
   ```
   app/build/outputs/aar/app-release.aar
   ```

## How to Use the Library
### Option 1: Local AAR
- Copy `app-release.aar` to your consuming project's `libs` folder.
- Add to your `build.gradle`:
   ```
   implementation files('libs/app-release.aar')
   ```

### Option 2: GitHub (Manual)
- Download the AAR from this repository and use as above.

## Project Structure
- `app/src/main/java/com/erwan/adminpanel/util/` — Utility classes
- `app/src/main/res/layout/` — Reusable layouts
- `app/src/main/assets/flags/` — Flag images

## Notes
- This module is a pure library. All application-specific code has been removed.
- If you want to publish to Maven or use JitPack, additional setup is required.
- For private repositories, use local AAR or GitHub Packages.

## License
Specify your license here (e.g., MIT, Apache 2.0).

---
_Last updated: March 8, 2026_
