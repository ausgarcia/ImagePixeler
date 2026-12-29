# ImagePixeler

![Screenshot](imageDot/ImageColorerScreenshot.png)

A [Processing](https://processing.org) sketch that breaks an image down into quadrants of average colors, recursively subdividing them into finer detail wherever you hover or touch. Runs on PC (Java mode) and Android.

## Features

- Interactive image pixelation: images start as coarse color blocks that subdivide into smaller, more detailed quadrants under the cursor/finger.
- Image selection menu with thumbnails for all bundled images.
- Landscape/portrait aware layout (full screen on both platforms).
- Ships with several sample images (`tree`, `waterfall`, `colors`, `me`, `overhang`); add your own easily (see below).
- Demo video included: `imageDot/imageColorer.mp4`.

## Release Status

No stable releases or prereleases have been published — the project is distributed as source. Build and run it yourself with the Processing IDE as described below.

## Running on PC

1. Open `imageDot/imageDot.pde` in the [Processing IDE](https://processing.org/download).
2. Ensure the mode selector in the top-right corner is set to **Java**.
3. Press the **Run** button.

## Running on Android

1. Open `imageDot/imageDot.pde` in the Processing IDE.
2. Connect your Android device with developer mode and USB debugging enabled — it should appear under **Android > Devices**.
3. Ensure the mode selector in the top-right corner is set to **Android** (requires the Processing Android Mode).
4. Press the **Run** button — the app is installed and launched on your device.

## Adding Your Own Images

1. Copy the image file into `imageDot/data/`.
2. Open `imageDot/data/images.txt` and add the image filename on a new line.

## Controls

- **Click/tap an image** on the selection screen to open it.
- **Hover (PC) / touch (Android)** over the image to subdivide regions into finer detail.
- **Backspace (PC) / Back button (Android)** to return to the selection screen.

## Tech Stack

- [Processing](https://processing.org) (Java mode / Android Mode)
- Project layout: `imageDot/imageDot.pde` (main sketch), `imageDot/ImageButton.pde` (menu buttons), `imageDot/AndroidManifest.xml`, `imageDot/data/` (images)
- `Garcia_Project1.zip` is an archived copy of the original class project submission.
