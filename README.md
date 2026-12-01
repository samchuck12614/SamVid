<div align="center">

![Logo](logo.png)
# SamVid Pro Studio – AI Video Editor for Windows

**All-in-One AI Video Automation & Viral Shorts Studio**

Turn a script, images, or long YouTube video into finished videos with AI scriptwriting (**Local Ollama + Free Cloud APIs**), Edge-TTS voiceovers, Whisper auto-captions, stock footage, and smart-cropped **Viral Shorts** for YouTube Shorts, Reels, and TikTok.

[![Download](https://img.shields.io/badge/Download-Latest%20Release-7C3AED?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/samchuck12614/SamVid/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-18181F?style=for-the-badge)
![UI](https://img.shields.io/badge/UI-Obsidian%20Violet%20Pro%20Studio-6D28D9?style=for-the-badge)
![License](https://img.shields.io/badge/License-Activation%20Required-10B981?style=for-the-badge)

</div>

---

## 🔥 What's New in Pro Studio
- **Obsidian Violet Pro Studio UI:** Modern 2-column workspace with a slim navigation rail, Dark & Light themes, sticky live previews, and a collapsible bottom **Render Queue** dock.
- **Free Cloud AI + Local Ollama (`AI Script Lab`):** Not limited to local models anymore! Connect **Google AI Studio (Gemini Flash)**, **Groq**, **OpenRouter (`:free` models)**, **Qwen (DashScope)**, or any **Custom OpenAI-compatible API** alongside **Local Ollama**. Select your model once and use it across the entire app.
- **Niche Frameworks (`Viral Shorts`):** Auto-detect video niche, apply proven viral retention rules, cold-open hooks, blueprint overlays, jump-cut silence removal, `-14 LUFS` loudness normalization, and export per-clip SEO metadata (`.txt` / `.json` + run report).

---

## ⬇️ Installation

1. Open the **[Releases page](https://github.com/samchuck12614/SamVid/releases/latest)**.
2. Download **`SamVid_Setup_x.x.x.exe`**.
3. Run the installer and follow the steps. No administrator rights are required.
4. On the **AI features** page you can optionally install **Ollama** and local models (`qwen2.5:3b` or `qwen3:8b`) — or **skip Ollama completely** and use free cloud APIs (Google Gemini, Groq, OpenRouter) inside **AI Script Lab**.
5. Launch **SamVid** from the Start menu or desktop shortcut.

**Updating:** Run the newer installer directly — it upgrades your existing installation while keeping all settings, API keys, and presets intact.

---

## ✨ Studio Workspaces

### 🎬 Media Studio *(Image & Voiceover Editor)*
- Build polished 1080p Landscape (`16:9`) or Portrait (`9:16`) videos from your images and audio (`MP3 / WAV / M4A`)
- Smooth Ken Burns zoom/pan motion & multi-image auto-fit to audio duration
- Real video transitions (`Crossfade`, `Fade to Black`, etc.)
- Live preview canvas, auto color enhancement, progress bar overlay, logo watermark, and background music with auto-ducking

### ✨ AI Script Lab *(Local + Free Cloud AI)*
- **6 AI Providers in one place:** **Local Ollama**, **Google AI Studio (Gemini)**, **Groq**, **OpenRouter (`:free`)**, **Qwen (DashScope)**, and **Custom OpenAI-Compatible URLs**
- **1-Click Start / Stop Ollama** for offline private generation, or **Test & Save** free cloud API keys with automatic model discovery
- Built-in presets: *YouTube Script Writer*, *Scene Breakdown*, *Image Prompts (Stable Diffusion)*, *Titles & SEO*, and *Custom Prompt*
- Fast Mode toggle, live streaming console, clean final output, and **1-click Send to Auto Video AI**
- Active AI model automatically powers scene planning in **Auto Video AI** and clip scoring in **Viral Shorts**

### 🎥 Auto Video AI *(Script-to-Video Builder)*
- Turn any script into a complete narrated stock video automatically
- AI-powered scene breakdown and visual search keyword extraction
- Stock videos & images from **Pexels**, **Pixabay**, and **Coverr** (with a clean collapsible API key bar)
- Free **Edge-TTS** AI voiceovers in multiple languages & accents (English, Urdu, Hindi, etc.) or upload your own audio
- Live caption preview, transitions, background music ducking, and GPU/CPU hardware rendering

### ⚡ Viral Shorts *(YouTube-to-Shorts Clipper)*
- Paste any YouTube link → self-updating downloader (`yt-dlp` + Deno runtime) → word-level Whisper transcription
- **Niche Frameworks:** *Auto-detect niche*, built-in niche modules, custom presets, *Cold Open* flash + bass hit, blueprint text overlays, viral score estimates, and `.txt` / `.json` / `_report.md` exports
- **Smart Crop:** Face-centered & active-speaker tracking for `9:16`, `1:1`, `4:5`, and `16:9`
- **Interactive Drag-and-Drop Caption Preview:** Drag captions anywhere on the frame with center snap guides and TikTok/Reels `9:16` safe-zone overlays
- **Pro Post-Production:** Silence removal (jump cuts), `-14 LUFS` loudness normalization, noise reduction, subtle zoom punch-ins, and background music bed

### 💬 Captions & Render Queue
- Word-level auto-captions powered by **OpenAI Whisper** (`tiny`, `base`, `small`) or import your own `.srt`
- 7 styles (*Bold Yellow*, *Standard White*, *Neon Blue*, *Karaoke Highlight*, *Pop-in Word*, *Boxed*, *Outline Bold*), custom colors/stroke/size, animations (*Fade*, *Pop*, *Slide Up*), and **Urdu / Arabic text shaping**
- Collapsible bottom **Render Queue** dock with multi-job concurrency, live progress, cancel/remove, and GPU (`NVENC` / `AMF` / `QSV` auto-detect) or CPU (`libx264`) export

---

## 📸 Screenshots
> Replace these filenames with fresh screenshots of the new **Obsidian Violet Pro Studio** UI in your repository.

| AI Script Lab | Viral Shorts |
|:---:|:---:|
| ![AI Script Lab](ai-studio.png) | ![Viral Shorts](Ai_Shorts00.png) |

| Media Studio | Auto Video AI |
|:---:|:---:|
| ![Media Studio](editor.png) | ![Auto Video AI](Ai_Builder00.png) |

---

## 💻 System Requirements

| | Minimum (Cloud AI / CPU) | Recommended (Local AI + GPU) |
|---|---|---|
| **OS** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **RAM** | 8 GB | 16 GB |
| **Disk** | 5 GB free *(when using Cloud AI)* | 20 GB free *(with local Ollama models)* |
| **GPU** | – | NVIDIA GPU for faster rendering & local Ollama |
| **Internet** | Needed for Cloud AI, TTS voiceover, stock media & first-time Whisper model | – |

---

## 🚀 Quick Start

**Option 1: Create a Video from a Script (`Auto Video AI`)**
1. Open **AI Script Lab** → choose **Google Gemini**, **Groq**, **OpenRouter**, or **Local Ollama** and select a model.
2. Generate a script and click **🎥 To Video AI** (or paste your script directly in **Auto Video AI**).
3. Add your free **Pexels / Pixabay / Coverr** API key under *Stock Media Keys*.
4. Pick AI voiceover, captions, and resolution → click **🎥 Build AI Video**.

**Option 2: Create Viral Clips from YouTube (`Viral Shorts`)**
1. Open **Viral Shorts**, paste a YouTube link, and click **Get Clip**.
2. Choose a **Genre** or **Niche Framework**, drag captions on the live preview, and adjust enhancements.
3. Click **⚡ Generate Viral Shorts**.

**Option 3: Build a Video from Images (`Media Studio`)**
1. Open **Media Studio**, add images and select your audio file.
2. Adjust transitions, captions, and Pro FX → click **🎬 Add to Render Queue**.

**Where are my files saved?**
Finished videos, settings, API config, and cache are stored in `%LOCALAPPDATA%\SamVid` (kept safe across app updates).

---

## 🔑 Activation

SamVid prompts for an activation key on first launch. Copy your **System Code** and send it to receive your key (**Lifetime Free for early users**):

📧 **mazadiqbal85@gmail.com**

---

## 🔧 Free API Setup Links

- **Free AI APIs (No Credit Card):** [Google AI Studio (Gemini)](https://aistudio.google.com/apikey) · [Groq](https://console.groq.com/keys) · [OpenRouter](https://openrouter.ai/keys)
- **Offline Local AI:** [Ollama](https://ollama.com/download) (`ollama pull qwen2.5:3b` or `qwen3:8b`)
- **Free Stock Media:** [Pexels](https://www.pexels.com/api/new/) · [Pixabay](https://pixabay.com/api/docs/) · [Coverr](https://coverr.co/developers)

---

## ❓ FAQ

**Windows shows a SmartScreen warning.**
The installer is not code-signed yet. Click *More info → Run anyway*.

**Google AI Studio gives a `429` rate-limit error.**
On Google's free tier, `Pro` models have zero free quota. Select **`gemini-flash-latest`**, **`gemini-3.8-flash`**, or **`gemini-3.5-flash-lite`** in the Active Model dropdown (or try **Groq** / **OpenRouter `:free`**).

**Do I need to install Ollama?**
No! Ollama is now completely optional. You can use free online APIs (**Google Gemini**, **Groq**, **OpenRouter**) directly in **AI Script Lab** without downloading gigabytes of local models.

**Captions do not work on first run.**
Check your internet connection once so the selected Whisper model (`tiny` / `base` / `small`) can download. After that it works offline.

**GPU rendering fails.**
Switch *Hardware Rendering* to **CPU (libx264)**.

---

## 📬 Support

Found a bug or have a feature idea? Open an [Issue](https://github.com/samchuck12614/SamVid/issues) or email **mazadiqbal85@gmail.com**.

<div align="center">

⭐ If SamVid helps your workflow, please star the repository!

</div>
