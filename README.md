# orgdl: macOS Downloads Organizer (Daemonized)
Automatically organizes your ~/Downloads folder into subfolders using native macOS File System Events.

---

## Overview
```
Usage: orgdl [commands]

Commands:
  watch               Start the background daemon to organize ~/Downloads
  stop                Stop the active orgdl daemon
  undo [all]          Open interactive undo mode with `undo`
                      Use `undo all` to move the last batch back to their original spots
  status              Check if the daemon is running and see the undo history count
  reset               Stop the daemon and clear all history & ignore lists
  list                Pretty print the undo history & ignore list
  -h | --help         Show help message

Conventions & Features:
  - The daemon only remembers the very last batch of moved files. 
    If a new file is downloaded/created/moved to the ~/Downloads folder, 
    the previous batch's undo history is overwritten.
  - If you `undo` a file, it is moved back to the root of 
    ~/Downloads and permanently ignored by the daemon so it won't be moved again.
  - If a ignored file is deleted/moved to a different location, 
    it will be removed from the ignore list automatically.
  - In-progress downloads (e.g., `.crdownload`, `.part`) are ignored until they are finished.
  - Hidden files and directories are completely ignored.

Default Categories:
  Images:       .jpg, .jpeg, .png, .gif, .heic, .webp, .tiff, .bmp
  PDFs:         .pdf, .epub, .mobi
  Apps:         .dmg, .pkg, .app
  Archives:     .zip, .tar, .gz, .rar, .7z, .sitx
  Documents:    .doc, .docx, .txt, .rtf, .csv, .xlsx, .ppt, .pptx, .odt
  Code:         .py, .js, .ts, .html, .css, .java, .cpp, .c, .sh, 
                .json, .xml, .rs, .go, .s, .asm
  Videos:       .mp4, .mov, .avi, .mkv, .wmv
  Audios:       .mp3, .wav, .aac, .flac, .m4a
  Others:       (Any file that doesn't match the above)

Examples:
  # Start the daemon to watch and organize ~/Downloads
  orgdl watch

  # Create some test files (they will be organized instantly)
  touch ~/Downloads/{photo.jpg,script.py,document.pdf}

  # Check what was moved in the last batch
  orgdl list

  # Interactively undo specific files from the last batch
  # (Restored files will be permanently ignored by the daemon)
  orgdl undo

  # Undo the entire last batch
  orgdl undo all

  # Check daemon status and history count
  orgdl status

  # Stop the daemon
  orgdl stop

  # Completely wipe state, history, and ignore list
  orgdl reset
```
---

## Installation & Setup
1. **Clone the repository and cd into the directory**:
   ```bash
   git clone https://github.com/taraqfarhan/orgdl
   cd orgdl
   ```

2. **Make the script executable**:
   ```bash
   chmod +x orgdl
   ```

3. **Add to PATH**:
   To use the `orgdl` command globally, symlink it to a directory in your shell's path (such as `/usr/local/bin`):
   ```bash
   ln -s "$(pwd)/orgdl" /usr/local/bin/orgdl
   ```
