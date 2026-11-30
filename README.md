# Downly

Downly is a Windows desktop application built with Python, `PySide6`, and `yt-dlp` for downloading YouTube videos and converting audio to MP3. It packages the Python runtime, GUI, and `FFmpeg` binaries into a single standalone Windows installer (`DownlySetup.exe`) so end users can run the app without opening a terminal or installing dependencies.

## Features

* **Video and Audio Downloads:** Downloads single videos and playlists in MP4 format or extracts MP3 audio with selectable bitrates (`128k`, `192k`, `320k`).
* **Bundled FFmpeg Detection:** Automatically locates `ffmpeg.exe` and `ffprobe.exe` in the application directory at runtime, eliminating system `PATH` configuration.
* **Clean Temporary File Handling:** Embeds video thumbnails and removes leftover `.jpg` or partial download files automatically upon completion or cancellation.
* **Windowless Desktop Interface:** Built with `PySide6` and compiled with `PyInstaller --windowed` so no console window appears during use.
* **One-Click Windows Installer:** Built with Inno Setup 7 (`setup.iss`) with Start Menu shortcuts, optional Desktop shortcut, and standard Windows uninstaller support.

## Architecture and Code Overview

### Project Structure

```text
downly/
├── main.py          # PySide6 GUI, yt-dlp worker logic, and runtime path resolution
├── icon.ico         # Application and installer icon bundled via PyInstaller
├── setup.iss        # Inno Setup 7 script that packages Downly.exe and FFmpeg
├── .gitignore       # Excludes .venv, build artifacts, FFmpeg binaries, and installers
├── README.md        # Project documentation and download instructions
└── LICENSE          # MIT License
