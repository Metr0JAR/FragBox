<p align="center"><img src="blob:https://chatgpt.com/07b8f6d9-f293-485c-b635-5ac5236503d0" width="250" alt="Fragbox logo"></p>

<h1 align="center">Fragbox</h1>

<p align="center">A lightweight game clipping and recording app for Windows, written in Rust.</p>

## Features
- **Instant clips:** press F8 to save the last few seconds (10 to 300)
- **Recording:** press F9 to start and stop
- **Capture choice:** a whole screen or a single app window
- **Audio mixer:** separate desktop and microphone volume
- **GPU encoding:** NVIDIA, AMD or Intel
- **Clip sound:** lets you know the video was saved
- **Settings:** FPS and video quality

## Requirements
- Windows 10 or 11
- A GPU with hardware video encoding

## Install
1. Download `FragboxSetup.exe` from the **Releases** page.
2. Run it. FFmpeg is included, so there's nothing else to install.

Windows may show a warning because the app isn't code-signed. Click **More info → Run anyway** if you trust the download.

## How to use
1. Open your game, then open Fragbox.
2. Choose what to capture, your desktop audio and your microphone.
3. Click **Start capture**.
4. Press **F8** to save a clip or **F9** to record.

Videos are saved in `Videos\Fragbox\<game name>`.

## Good to know
- App capture records one window's picture, but audio still includes all desktop sound.
- After restarting a game, click **Refresh** and select it again.
- If a game shows up black or frozen, try **Fullscreen Windowed** mode.
- Settings reset when you close the app.

## Build from source
Install Rust, the Visual Studio C++ build tools, FFmpeg 8.1 or newer and Inno Setup, then run `build.bat`.

## Credits
The installer includes [FFmpeg](https://ffmpeg.org), licensed under GPL v3.

- Build: https://github.com/BtbN/FFmpeg-Builds
- Source: https://github.com/FFmpeg/FFmpeg
- License: https://www.gnu.org/licenses/gpl-3.0.html

## License
Fragbox's own code is released under the MIT License.
