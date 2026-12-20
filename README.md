# Homebrew tap for Dumptruck

Dumptruck copies camera cards to backup drives, verifies the copies and writes offload reports and ASC MHL manifests. Select the mounted volume to back up the whole card. Verifying a folder or a selection of clips never clears the card. Dumptruck cannot erase media.

Open **Shoot Day** with **Shift-Command-D** to track camera and sound rolls, search clips, run QC, check drives and queue archive copies. Projects require two independent verified copies by default. You can require three and add QC or editorial sign-off.

## Install

```bash
brew tap MIM18-code/dumptruck
brew trust MIM18-code/dumptruck
brew install --cask dumptruck
```

Recent Homebrew refuses casks from third-party taps until you trust the tap once; that is the second line. The app is signed with MindInMotion LLC's Developer ID and notarized by Apple, so it opens on first launch with no extra step.

Requires Apple Silicon and macOS 14 or later. Finish all transfers and checks, then quit Dumptruck before running `brew upgrade --cask dumptruck`. To remove the app, run `brew uninstall --cask dumptruck`. Adding `--zap` also removes preferences and the contents of `~/Library/Application Support/Dumptruck`, including local receipts and backups stored there.

## Camera formats

The cask includes optional RED, Blackmagic and ARRI helpers for metadata and thumbnails. Dumptruck asks you to accept their separate terms before using them. You can copy and verify media without enabling the helpers.

## Beta

This is a public beta. **SAFE TO CLEAR** means the whole-card job met its requirements at the time of verification. Check the current card status, copies and reports before erasing any original media.

Source code, releases and issues: [MIM18-code/dumptruck](https://github.com/MIM18-code/dumptruck). Dumptruck is Apache-2.0; the bundled camera components carry their own terms.
