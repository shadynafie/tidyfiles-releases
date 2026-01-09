# TidyFiles

TidyFiles is a cross-platform desktop app that renames files based on their actual content. It reads documents, spreadsheets, images, and media to produce clean, semantic filenames you can trust. Use it for a single file, a whole folder, or an always-on watch folder.

This repository hosts the public releases (DMG and EXE) for easy downloads and update tracking.

## Quick Download
<div>
  <a href="https://github.com/shadynafie/tidyfiles-releases/releases/latest/download/TidyFiles.dmg">
    <img src="https://img.shields.io/badge/Download-macOS%20DMG-black?style=for-the-badge&logo=apple" alt="Download macOS DMG" />
  </a>
  <a href="https://github.com/shadynafie/tidyfiles-releases/releases/latest/download/TidyFiles.exe">
    <img src="https://img.shields.io/badge/Download-Windows%20EXE-black?style=for-the-badge&logo=windows" alt="Download Windows EXE" />
  </a>
</div>

## What TidyFiles Does
- Reads file content and metadata to generate meaningful names.
- Supports AI renaming (TidyFiles AI) or offline pattern renaming.
- Handles single file, batch folders, and watch folders.
- Keeps a local rename history with undo.

## How It Works (High Level)
1) You drop a file or folder into TidyFiles.
2) The app extracts content and metadata locally.
3) Based on your mode, it generates a suggested filename:
   - Offline mode: pattern-based rules.
   - TidyFiles AI: cloud AI with usage limits.
   - BYO API: your own key, your own model.
4) You confirm the rename (single/batch) or let watch folders auto-rename.

## Modes and Tiers
TidyFiles supports multiple ways to work, depending on your plan.

### Guest (no login)
- Offline rename only.
- Single file mode.

### Free
- Offline rename.
- TidyFiles AI with a small monthly allowance (10 smart renames).

### Pro (subscription)
- Everything in Free.
- 500 smart renames per month.
- Batch processing and watch folders.

### Studio (lifetime)
- Offline rename.
- Bring Your Own API key (OpenAI, Gemini, Anthropic).
- Batch processing and watch folders.
- Studio uses your API and does not consume TidyFiles AI credits.

## Supported File Types
- Images: .jpg, .jpeg, .png, .webp, .gif, .heic, .bmp, .tiff
- Documents: .pdf, .txt, .doc, .docx, .md, .rtf
- Spreadsheets: .csv, .xlsx, .xls
- Presentations: .ppt, .pptx, .key
- Audio: .mp3, .wav, .flac, .m4a, .ogg, .aiff
- Video: .mp4, .mov, .avi, .mkv, .webm

## Installation

### macOS
1) Download the DMG.
2) Open it and drag TidyFiles into Applications.
3) First run may be blocked by Gatekeeper. If so:
   - Right click the app and choose Open.
   - Or go to System Settings > Privacy & Security and allow it.

### Windows
1) Download the EXE installer.
2) Run it to install TidyFiles.
3) SmartScreen may show a warning for unsigned apps. Click "More info" and "Run anyway."

Note: The app is not yet signed or notarized. Developer certificate signing is planned.

## App Walkthrough

### Single File
1) Drag and drop a file into the Single File page.
2) Click Analyze to generate a suggestion.
3) Edit the filename if needed.
4) Click Rename.

### Batch Processing (Pro / Studio)
1) Choose a folder.
2) Click Generate Names.
3) Review suggestions and select files.
4) Click Rename Selected.

### Settings
- Choose your renaming mode (Offline / TidyFiles AI / BYO API).
- For Studio, enter your API key.
- Configure auto-organize strategy (flat, by type, by date).
- Enable watch folders and background mode.

### Watch Folders (Pro / Studio)
1) Add one or more folders in Settings.
2) Enable Watch.
3) New files added to those folders will be renamed automatically.

### History
Every rename is recorded locally. You can review and undo recent changes in the History tab.

## Privacy and Data
- Offline mode: everything stays on your device.
- TidyFiles AI: content is sent to the cloud AI for naming.
- BYO API: content is sent directly to your chosen provider using your key.

## Common Questions

### Why does the filename sometimes include a suffix?
If two files would end up with the same name, the app appends a suffix like -01, -02 to avoid overwriting.

### Does the app support large images?
Yes. Images are resized before analysis to keep requests fast and stable.

### Why does macOS or Windows warn about the app?
The app is not yet signed or notarized. This will be addressed before public launch.

## Upgrade and Account
Upgrades happen at https://tidyfiles.app. After payment, your tier updates in the app.

## Release Notes
Each release is tagged here in GitHub Releases. Download counts are tracked per asset.

---

Website: https://tidyfiles.app
Private app repo: https://github.com/shadynafie/tidy-files-ai
