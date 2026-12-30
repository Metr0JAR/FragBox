<p align="center">
  <img src="logo.png" width="220" alt="Fragbox logo">
</p>

<h1 align="center">Fragbox</h1>

<p align="center">
  <b>Clip the play. Keep your FPS in mind.</b><br>
  A lightweight game clipping and recording app for Windows, written in Rust.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-e5141e?style=for-the-badge" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Made%20with-Rust-111111?style=for-the-badge&logo=rust" alt="Made with Rust">
  <img src="https://img.shields.io/badge/License-MIT-ffffff?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Download Fragbox</b></a>
</p>

---

## ✨ Features

| | |
|---|---|
| 🎬 **Instant clips** | Save the last 10 to 300 seconds with **F8** |
| 🔴 **Recording** | Start and stop with **F9** |
| 🖥️ **Capture choice** | Whole screen or a single app |
| 🎚️ **Mixer** | Desktop and mic volume with live meters |
| 🖼️ **Gallery** | Thumbnails, play and delete inside the app |
| ⚡ **GPU encoding** | NVIDIA, AMD and Intel |
| 🎨 **Design** | Dark red theme with animated buttons |

## 🚀 Quick start

1. Download the installer from [Releases](../../releases/latest) and run it.
2. Open your game, then open Fragbox.
3. Pick what to capture and your audio devices.
4. Click **Start capture**.
5. Press **F8** when something good happens.

Your videos are in the **Gallery** tab and in `Videos\Fragbox`.

> [!NOTE]
> Fragbox isn't code-signed yet, so Windows may warn you. If you trust the download, click **More info → Run anyway**.

## 💡 Tips

- App capture records one window, but audio includes all desktop sound.
- Restarted your game? Click **Refresh** and select it again.
- Black or frozen video? Try **Fullscreen Windowed** mode.

## 🛠️ Build from source

Install Rust, the Visual Studio C++ build tools, FFmpeg 8.1+ and Inno Setup, then run `build.bat`.

## ❤️ Credits

The installer includes [FFmpeg](https://ffmpeg.org) under [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html).
[Build](https://github.com/BtbN/FFmpeg-Builds) · [Source](https://github.com/FFmpeg/FFmpeg)

## 📄 License

Fragbox's own code is released under the MIT License.
