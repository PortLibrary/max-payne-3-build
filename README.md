# Max Payne 3 for iPhone and iPad · Build your own IPA

Build **Max Payne 3** (Xbox 360, 2012) as a native iOS app from your own discs. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#MPayne3iOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Max Payne 3 on PortLibrary](https://portlibrary.com/port/max-payne-3-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/MPayne3iOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Max Payne 3 already selected. The game files have to come from discs you own.

## What you need

- A free GitHub account
- Both Xbox 360 discs as full, unpacked ISO images. Disc 1 is enough for the build, but the story continues on Disc 2
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 1, single player and multiplayer | `1DFE6863` | 0.0.0.6 | `default.xex` for the build, and the ISO to play |
| Disc 2, single player | `1FE2BB66` | 0.0.0.6 | The ISO to play |

Other revisions are refused, because the files are checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `MPayne3iOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#MPayne3iOS), tap **Choose ISO from Files** and pick your Disc 1 image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took just under three minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy both disc images into the app's Documents folder, with these exact names:
   - Disc 1: `Max Payne 3.iso`
   - Disc 2: `Max Payne 3 Disc 2.iso`
3. Open the app. The first launch builds the shaders behind a **Preparing shaders** screen.
4. The intro film lasts about 4 minutes the first time and cannot be skipped. Later launches go straight to the menu.

The app changes discs by itself. Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | About 7 minutes of Chapter 1 were played at 33 FPS. The app now holds an even 30 FPS, measured on a Mac |
| Campaign | Nothing after Chapter 1 has been tried, including the change to Disc 2 |
| Saves | Written on the iPhone Duo. On a Mac, **Continue** resumes a saved game |
| Arcade and Multiplayer | Not tried |

A new effect can pause the game the first time it is drawn. The longest frame in Chapter 1 was 298 ms. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of Disc 1, not an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |
| The game waits when it changes discs | Check that `Max Payne 3 Disc 2.iso` is in the app's folder with that exact name |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Max Payne and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
