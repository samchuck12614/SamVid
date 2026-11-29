<div align="center">

![Editor](logo.png)
# SamVid – AI video editor for Windows.

**Tool perfection for Automation**

Turn a script into a video with AI voiceover, auto-captions (Whisper), stock footage, and AI Shorts. Works offline with Ollama. Create short-form clips for YouTube Shorts, Reels, and TikTok.

[![Download](https://img.shields.io/badge/Download-Latest%20Release-2563EB?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/samchuck12614/SamVideoEditor-Updates/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-lightgrey?style=for-the-badge)
![License](https://img.shields.io/badge/License-Activation%20required-orange?style=for-the-badge)

</div>

---

## ⬇️ Installation

1. Open the **[Releases page](https://github.com/samchuck12614/SamVideoEditor-Updates/releases/latest)**.
2. Download **`SamVid_Setup_x.x.x.exe`**.
3. Run the installer and follow the steps. No administrator rights are needed.
4. On the **AI features** page you can choose to:
   - install **Ollama** (needed for AI Studio) if it is not already on your PC,
   - download the AI model **qwen2.5:3b** (about 2 GB, fast, CPU friendly),
   - optionally download **qwen3:8b** (about 5 GB, best quality, GPU recommended).
5. Launch **SamVid** from the Start menu or the desktop shortcut.

> The AI downloads need an internet connection. You can skip them and install Ollama later from [ollama.com](https://ollama.com).

**Updating:** just run the newer installer — it upgrades the existing installation and keeps your settings and projects.

---

## ✨ Features

### 🎞️ Editor
- Build videos from your own images and audio (MP3 / WAV / M4A)
- Smooth zoom effect on images
- Transitions: Crossfade, Fade to Black
- Auto-fit image length to the audio
- 1080p Landscape and Portrait (YouTube, Shorts, Reels, TikTok)

### 🤖 AI Studio
- Write scripts with local AI models through **Ollama** — private and free, no cloud account
- **Start / Stop Ollama** with one click, directly from the app
- Ready presets: YouTube Script Writer, Scene Breakdown, Image Prompts, Titles & SEO
- Fast Mode for quicker answers
- Send the finished script straight to the AI Builder

### 🎥 AI Builder
- Script → full video in one click
- AI voiceover in many languages and voices (English, Hindi, Urdu and more)
- Stock video or images from Pexels, Pixabay and Coverr
- Automatic scene detection from your script

### ✂️ AI Shorts
- Turn long videos into short vertical clips
- Face-centered smart crop for portrait framing
- Built-in downloader that **updates itself** automatically, so it keeps working when YouTube changes

### 💬 Captions
- Automatic captions from audio using Whisper (word-level timing)
- Or load your own `.srt` file
- Caption styles: Bold Yellow, Standard White, Neon Blue
- Position and animation control (fade, slide)
- Arabic / Urdu text shaping support

### ⚙️ Tools
- Render queue with live progress and cancel
- Several videos rendering at the same time
- CPU or NVIDIA GPU rendering
- Light and Dark theme
- Built-in update checker

---

## 📸 Screenshots
**Editor**
![Editor](editor.png)
| AI Studio | AI Builder |
|:---:|:---:|
| ![AI Studio](Ai_Studio00.png) | ![AI Builder](ai-builder.png) |

---
**AI Shorts**
![AI Shorts](Ai_Shorts00.png)

## 💻 System Requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 |
| RAM | 8 GB | 16 GB |
| Disk | 15 GB free (app + AI model) | 20 GB free |
| GPU | – | NVIDIA GPU for faster rendering and AI |
| Internet | Needed for setup, AI voiceover, stock media and first-time captions | – |

---

## 🚀 Quick Start

**Make a video from a script**
1. Open the **AI Builder** tab.
2. Paste your script (or generate one in **AI Studio**).
3. Add your free Pexels / Pixabay key and click **Save Keys**.
4. Choose voice, captions and resolution.
5. Click **Build AI Video**.

**Make a video from your own images**
1. Open the **Editor** tab.
2. Add images and select your audio.
3. Choose captions and transitions.
4. Click **Add to Render Queue**.

**Where are my files?**
Finished videos, settings and cache are stored in `%LOCALAPPDATA%\SamVid` (paste this into the File Explorer address bar to open it). They are kept when you update the app.

---

## 🔑 Activation

The app asks for an activation key on first launch. Send your **Machine ID** (shown in the activation window) to receive your key (**Lifetime Free for 50 users**).

📧 **mazadiqbal85@gmail.com**

---

## 🔧 Optional Setup

- **Free stock media keys:** [Pexels](https://www.pexels.com/api/new/) · [Pixabay](https://pixabay.com/api/docs/) · [Coverr](https://coverr.co/developers)
- **More AI models:** open a terminal and run `ollama pull <model-name>`, then click *Refresh Ollama Connection* in AI Studio.
- **Captions:** the first run downloads a small Whisper model (~140 MB). After that it works offline.

---

## ❓ FAQ

**Windows shows a SmartScreen warning.**
The app is not code-signed yet. Click *More info → Run anyway*.

**Ollama: "Not running" in AI Studio.**
Click **▶ Start Ollama**. If it says Ollama is not installed, install it from [ollama.com](https://ollama.com) (or re-run the SamVid installer and tick the Ollama option).

**No AI models in the list.**
Pull one with `ollama pull qwen2.5:3b or qwen3:8b(Recommended)`, then click *Refresh Ollama Connection*.

**Captions do not work.**
Check your internet connection on the first run — the Whisper model is downloaded once.

**Shorts downloads fail.**
Make sure you are online. The downloader updates itself at startup, then restart the app once so the new version is used.

**GPU rendering fails.**
Switch *Rendering* to **CPU (libx264)**.

**How do I uninstall?**
Use *Windows Settings → Apps → SamVid*. The uninstaller asks whether to also delete your settings and cache.

---

## 🔄 Updates

The app checks this repository for new versions automatically. Download the latest installer from the [Releases](https://github.com/samchuck12614/SamVideoEditor-Updates/releases) page — the changelog is listed with every release.

---

## 📬 Support

Found a bug or have an idea? Open an [Issue](https://github.com/samchuck12614/SamVideoEditor-Updates/issues) or email **mazadiqbal85@gmail.com**.

---

<div align="center">

⭐ If this tool helps you, please star the repository!

</div>
