# LibreSprite [![Liberapay](https://i.imgur.com/UOLKpPA.png "Support our work")](https://liberapay.com/LibreSprite/)
[![Linux](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeLinux.yml/badge.svg)](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeLinux.yml) [![Windows x64](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeWin64.yml/badge.svg?branch=master)](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeWin64.yml) [![MacOS](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeMacOs.yml/badge.svg)](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeMacOs.yml) [![Android](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeAndroid.yml/badge.svg)](https://github.com/LibreSprite/LibreSprite/actions/workflows/cmakeAndroid.yml)

## 🎨 This fork — LibreSprite for Samsung tablets (Android)

A fork of [LibreSprite](https://github.com/LibreSprite/LibreSprite) packaged as an **Android APK** and tuned for Samsung tablets — built and tested on a **Galaxy Tab S7 FE** with the S Pen, the Book Cover keyboard, and Samsung DeX. A pre-built APK is on the [**Releases**](../../releases) page. The Android wrapper lives in the companion fork [**ls-android-deps**](https://github.com/howdid1gethere/ls-android-deps).

> Based on the LibreSprite **v1.2** tag. These changes are also offered back upstream in [LibreSprite#631](https://github.com/LibreSprite/LibreSprite/pull/631) and [ls-android-deps#2](https://github.com/LibreSprite/ls-android-deps/pull/2).

### What's different from upstream

**Tablet input & Samsung DeX**
- **Fixed the DeX "maximize" crash** — the app no longer tears itself down when maximized in DeX (it opens as a large window; manual maximize works).
- **Stylus palm rejection** for the S Pen — resting your palm no longer draws or triggers pan/zoom.
- **Hardware-keyboard shortcuts** (Samsung Book Cover keyboard) reach the app, without the on-screen keyboard stealing focus.
- **Pen/touch input coalescing** — high-rate pen/finger input no longer floods the event queue, so the Line tool (and others) stop lagging behind the cursor.

**Palettes**
- Import **Adobe Swatch Exchange (`.ase`)** palettes.
- **Save** and **Delete** palette commands.
- Saved palettes are stored in a local folder and **linked into "Available palettes"**, so they appear directly instead of having to be re-loaded from a file each time.

**Storage & files**
- User files (palettes, config) live in **`/storage/emulated/0/LibreSprite/`** — visible in a file manager and surviving "clear cache."
- "Open containing folder" opens **Samsung My Files** (with a Storage-Access-Framework fallback).

**Build**
- Android APK built from the v1.2 source + the `ls-android-deps` wrapper, with CMake/NDK fixes (MSVC guards, bundled `tinyxml2` for the codegen host, `dlfcn.h` fallback, `GEN_ONLY` codegen pass).

### Known limitations
- The pre-built APK is a **debug build** (not release-signed).
- In DeX it opens as a **large window, not fully maximized** (the trade-off for fixing the crash).
- The **Line tool** still drops some frames on long strokes — the input lag is fixed; the remaining cost is preview rendering.

---

## Introduction
LibreSprite is a free and open source program for creating and animating your sprites.
* Real-time animation previews.
* Onion skinning.
* Multiple sprites can be edited at once.
* Ready to use palettes, or make your own.
* Sprites are composed of both layers & frames.
* Tiled drawing mode, useful to draw patterns and textures.
* Pixel precise tools like filled contour, polygon, shading mode, etc.
* Several file types supported for your sprites and animations.

## Download
Get the [latest release](https://github.com/LibreSprite/LibreSprite/releases/latest) for Linux, MacOS, Windows or Android.

## History
LibreSprite originated as a fork of [Aseprite](https://www.aseprite.org), developed by [David Capello](https://github.com/dacap). Aseprite used to be distributed under the GNU General Public License version 2, but was moved to a proprietary license on [August 26th, 2016](https://github.com/aseprite/aseprite/commit/5ecc356a41c8e29977f8608d8826489d24f5fa6c).

This fork was made on the [last commit](https://github.com/aseprite/aseprite/commit/03be4aa23db465219962f4c62410f628e7392545) covered by the GPL version 2 license, and is now developed independently of Aseprite.

## Contributing
As LibreSprite has a newly budding community, we need help building the infrastructure of our development, support, and news networks. If you would like to help, please make yourself known at our [Discord](https://discord.gg/95gbyU5) or [Matrix](https://matrix.to/#/%23libresprite:matrix.org), and checkout our guide on [contributing](CONTRIBUTING.md).

## Compiling
Don't worry, it isn't as hard as you might think! Just follow the instructions [here](INSTALL.md).

## Theming
Don't like the default look of Libresprite? Don't panic, you can download from the Libresprite [resources](https://libresprite.github.io/#!/resources) repo. 

## License
This program is distributed under the [GNU General Public License Version 2](LICENSE.txt).

## Credits
An ***enormous*** thank you to the original developers of [Aseprite](https://www.aseprite.org), without them and their original licensing this project wouldn’t exist. Additional shout-outs are given in the [list of contributors](CONTRIBUTORS.md). If you have submitted work to LibreSprite and would like to have your name on the list, please create a pull request or get in touch and we’ll make it happen.
