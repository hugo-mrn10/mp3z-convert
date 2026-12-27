# MP3Z Converter for Kobo

A simple, minimalist tool to convert and package audio files into Kobo-compatible `.mp3z` archives (uncompressed ZIP `STORE`).

**Live tool:** https://hugo-mrn10.github.io/mp3z-convert/

## Features

- **Two modes in one page:**
  - **Browser mode** — No install required. Drop your files, reorder them, choose a quality, and download the `.mp3z` directly. Runs locally in a Web Worker (nothing is uploaded).
  - **Command line mode (FFmpeg)** — Faster for large folders. Generates a ready-to-paste command for Windows (PowerShell), macOS, or Linux.
- **Kobo-ready format:**
  - Uncompressed ZIP (`STORE` method)
  - ASCII-only, numbered filenames at the root of the archive
  - Automatic `> 200 MB` warning (practical stability limit on Kobo e-readers)
- **Quality options:**
  - `128 kbps (recommended)` — Best balance between audio quality and size (~3.5 h under 200 MB)
  - `64 kbps (smaller file)` — Fits more audio under 200 MB (~7 h)
  - `Keep MP3 as-is` — Copies existing `.mp3` files without re-encoding
- **Minimalist e-reader aesthetic:** System serif and monospace fonts, light/dark mode support, zero build step.

## Usage

### Option 1 - Browser
1. Open https://hugo-mrn10.github.io/mp3z-convert/
2. Drop your audio files (or click to select them) and drag to reorder if needed.
3. Choose a file name (defaults to `audiobook.mp3z`) and quality (`128 kbps` recommended).
4. Click **Convert to .mp3z** and copy the resulting file to your Kobo.

### Option 2 - Command line (faster for large folders)
1. Switch to **Command line (faster)** on the page.
2. Enter the path to the folder containing your audio files.
3. Copy the generated command, paste it into **PowerShell** (Windows) or **Terminal** (macOS/Linux), and press **Enter**.
4. The `.mp3z` file is saved **one level above** your source folder so your original files stay untouched.

#### Installing FFmpeg (if needed)
- **Windows:** `winget install --scope user Gyan.FFmpeg`
- **macOS:** `brew install ffmpeg`
- **Linux:** Install `ffmpeg` and `zip` using your distribution's package manager (`apt`, `dnf`, `pacman`, etc.)

## Notes

- Kobo e-readers generally handle `.mp3z` archives best when kept **under 200 MB** per file. For longer audiobooks, split them into multiple parts (e.g. `book_part1.mp3z`, `book_part2.mp3z`).
- Supported input formats include MP3, WAV, FLAC, OGG, M4A, AAC, OPUS, and WMA.
