# 📖 How to Use MEDIO — Complete User Guide

Welcome to **MEDIO**, your all-in-one offline-first Android suite uniting a **Studio Gallery**, **Video Player**, **Music Player**, and **Secure File Manager**. This guide walks you through every feature, shortcut, gesture, and security tool.

---

## 📋 Table of Contents
1. [Getting Started & Permissions](#1-getting-started--permissions)
2. [Navigation Styles (Classic, Island, Sidebar)](#2-navigation-styles)
3. [Studio Gallery & Photo Editor](#3-studio-gallery--photo-editor)
4. [Universal Video Player](#4-universal-video-player)
5. [Hi-Fi Music Player](#5-hi-fi-music-player)
6. [File Manager, Archives & Document Reader](#6-file-manager-archives--document-reader)
7. [Security Vault & Safe Trash](#7-security-vault--safe-trash)
8. [Frequently Asked Questions (FAQ)](#8-frequently-asked-questions)

---

## 1. Getting Started & Permissions

### Installation
1. Download **`MEDIO-v1.1.2-arm64.apk`** from the [GitHub Releases](https://github.com/anivimorthala/MEDIO/releases/tag/v1.1.2) page.
2. Tap the downloaded file in your notification bar or file manager.
3. If prompted with *"For your security, your phone is not allowed to install unknown apps from this source"*, tap **Settings** and enable **"Allow from this source"**.
4. Tap **Install** and open **MEDIO**.

### Required Permissions
MEDIO operates **100% offline** and only requests local device permissions necessary to manage and play your media:
- **Storage / All Files Access**: Needed to index and manage photos, videos, music, and documents on your device storage and SD card.
- **Audio & Media**: Needed on Android 13+ to query your local media library cleanly through Android MediaStore.
- **Biometrics (Optional)**: Used exclusively on-device to unlock your private Security Vault with your fingerprint or face.

---

## 2. Navigation Styles

MEDIO is designed for one-handed ergonomics. You can switch between three distinct navigation styles in **Settings → Navigation**:

1. **Classic Mode**:
   - Clean, upward-responsive bottom navigation bar for quick 1-tap switching between Gallery, Videos, Music, and Files.
   - Designed for traditional Android muscle memory.
2. **Dynamic Island Mode**:
   - A modern floating pill at the top/bottom that displays real-time playback status (now-playing song, video playback, active transfers).
   - Tap the island to expand interactive controls or jump directly to the active media screen.
3. **Floating Edge Sidebar**:
   - A swipeable drawer accessible from curved or flat screen edges.
   - Can be docked to the **Left** or **Right**, and moved **Up** or **Down** to suit your grip.

---

## 3. Studio Gallery & Photo Editor

### Photo Browsing & Fullscreen Viewer
- **Timeline & Albums**: Switch between chronological timeline view and folder-based album organization.
- **Fullscreen View**: Tap any photo to enter immersive fullscreen view. Top and bottom chrome fades away automatically for an uninterrupted view.
- **EXIF Inspector**: Swipe up on any photo to inspect camera metadata, aperture, ISO, shutter speed, resolution, file size, and date taken.
- **High Refresh Rate**: Silky-smooth 90Hz / 120Hz scrolling with instant thumbnail caching.

### Built-in Studio Photo Editor
Tap the **Edit** icon on any photo to launch the offline editor:
- **Crop & Straighten**: Freeform crop, locked aspect ratios (1:1, 4:3, 16:9, 9:16), 90° rotation, horizontal/vertical flipping, and fine degree straightening.
- **Adjustments**: Sliders for Exposure, Brightness, Contrast, Highlights, Shadows, Saturation, Warmth, Tint, and Vignette. Double-tap any slider to reset to neutral.
- **Filters**: 12 non-destructive creative presets (Vivid, Warm, Cool, Noir, Vintage, etc.) with adjustable strength.
- **Markup & Neon Pen**: Draw directly on photos using Pen, Marker, or Glowing Neon brushes with full RGB palette selection.
- **Mosaic / Privacy Blur**: Tap **Mosaic** in the markup workspace to blur sensitive areas (faces, license plates, private numbers).
- **Text & Stickers**: Add custom text overlays with customizable typography (Sans, Serif, Monospace, Script), shadow/outline/neon looks, and colorful emojis.
- **Custom Watermarks**:
  - Add date stamps (Film LED, Polaroid, EXIF bar).
  - Tap **Location** to enter your custom city/country watermark (`📍 City, Country`).
  - Long-press or tap the edit pencil to update location text at any time. Zero hardcoded locations.
- **Undo / Redo & Save**: Up to 60 undo steps. Saves directly to `Pictures/MEDIO/Edited` and indexes automatically into your gallery.

---

## 4. Universal Video Player

### Playback & Formats
- Supports **MP4, MKV, WebM, AVI, MOV, 3GP, FLV** with hardware acceleration.
- Automatic resume position: picks up exactly where you left off.

### Intuitive Gesture Controls
- **Brightness**: Swipe vertically on the **left half** of the screen.
- **Volume**: Swipe vertically on the **right half** of the screen.
- **Fast Seek**: Double-tap on the right side to jump +10 seconds; double-tap on the left side to rewind -10 seconds.
- **Pinch to Zoom**: Seamlessly scale videos between 16:9 fit, original aspect ratio, and full-screen crop.

### Subtitles & Audio Tracks
- **Subtitle Selector**: Supports embedded MKV subtitle tracks and external `.srt` / `.vtt` subtitle files.
- **Audio Switcher**: Switch between multi-language audio streams without restarting playback.
- **Background Playback & PiP**: Keep listening to video audio when locking your screen or switch to floating Picture-in-Picture mode while multitasking.

---

## 5. Hi-Fi Music Player

### Audio Engine & Format Support
- Bit-perfect playback for **FLAC, MP3, WAV, AAC, OGG, OPUS, and M4A**.
- Built-in equalizer and gapless playback transition.

### Synchronized Lyrics (.lrc)
- Put an `.lrc` file with the same name next to your song (e.g. `Song.mp3` and `Song.lrc`).
- MEDIO automatically renders a real-time, auto-scrolling karaoke view on the Now Playing screen. Tap any lyric line to jump directly to that timestamp.

### Library & Queue Management
- Browse by **Tracks, Artists, Albums, Genres, Folders, and Playlists**.
- **Smart Queue**: Drag-and-drop reordering, swipe-to-remove, shuffle, and repeat modes.
- **System Media Session**: Control playback, seek, and view album artwork directly from Android's lockscreen and notification drawer.

---

## 6. File Manager, Archives & Document Reader

### File Navigation & Operations
- Dual view: **Categorized Cards** (Images, Videos, Audio, Documents, Archives, APKs) and **Full Storage Directory Tree** (Internal Storage + SD Card).
- Multi-select files for Batch Copy, Move, Rename, Share (via native Android system share sheet), and Delete.

### Archive Engine (ZIP, 7z, RAR)
- **Extraction**: Extract and decompress `.zip`, `.7z`, `.tar`, and `.rar` (including RAR4 and RAR5 formats) with full password support.
- **Compression**: Select any files or folders to create new compressed `.zip` or `.7z` archives directly on-device.

### Native Document Readers
Read documents without installing third-party office apps:
- **PDF Viewer & Merger**: High-resolution rendering, page jump, text search with live highlights, and near-instant text-preserving PDF merging.
- **Word (.docx)**: Pure offline layout rendering for headings, lists, tables, and styles.
- **Excel (.xlsx / .csv)**: Multi-sheet browsing, cell formatting, drag column edges to resize, and double-tap a column letter to auto-fit.
- **PowerPoint (.pptx)**: Visual slide deck rendering with shape fills and text layout.

---

## 7. Security Vault & Safe Trash

### 🔐 Zero-Knowledge Security Vault
Keep your most confidential photos, videos, and documents private:
- **Military-Grade Encryption**: Files are encrypted with **AES-256** stream cipher using keys derived via **PBKDF2** with secure random salts.
- **Biometric & PIN Access**: Unlock instantly with your fingerprint, face authentication, or master passcode.
- **Zero Cloud Exposure**: The vault database and keys reside exclusively in Android Hardware Keystore.
- **Encrypted Backup & Recovery Key**: Generate a 16-word recovery key or export an encrypted backup file to safely restore your vault if you switch devices.

### ♻️ 30-Day Safe Trash
- When you delete files from the Gallery or File Manager, they are moved to the **MEDIO Recycle Bin**.
- Files remain safely recoverable for **30 days** before automatic permanent deletion.
- You can restore files back to their exact original folder with one tap, or manually empty the trash whenever you want to reclaim storage immediately.

---

## 8. Frequently Asked Questions (FAQ)

#### Q: Does MEDIO need an internet connection?
**A:** No. MEDIO is built from the ground up as a **100% offline application**. It has zero internet-dependent features and does not transmit any data.

#### Q: Which APK should I install?
**A:** Download **`MEDIO-v1.1.2-arm64.apk`**. Over 99% of Android phones released in the last 8 years use 64-bit ARM processors. If you have an older phone (32-bit), download `MEDIO-v1.1.2-arm32.apk`.

#### Q: How do I backup my playlists and vault?
**A:** Go to **Settings → Backup & Restore**. You can export an encrypted backup file containing your playlists, favorites, and settings, and restore it on any device.

#### Q: How do I report issues or suggest features?
**A:** Join the official **[MEDIO Community on Telegram](https://t.me/MEDIOCommunity)** (@MEDIOCommunity) or open an issue on the [GitHub Repository](https://github.com/anivimorthala/MEDIO/issues).