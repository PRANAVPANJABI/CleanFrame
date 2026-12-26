<div align="center">

# ✨ CleanFrame

**Local, Zero-Upload Watermark Remover for Images & Videos (Browser + FFmpeg `delogo`)**

[![Live Demo](https://shields.io)](https://github.io)
[![Status](https://img.shields.io/badge/STATUS-ACTIVE-34d399?style=for-the-badge)](#)
[![Privacy](https://img.shields.io/badge/PRIVACY-100%25_LOCAL-8b5cf6?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/LICENSE-MIT-fbbf24?style=for-the-badge)](#)

<p>
  Most online watermark removers force you to <strong>pay a subscription, create an account, or upload private files to unknown servers</strong>.<br />
  <strong>CleanFrame</strong> runs 100% inside your browser — free, offline-friendly, no login, and zero uploads.
</p>

[🚀 **Try Live Demo**](https://github.io) • [⚡ **Features**](#-features) • [🧑‍🎨 **Target Users**](#-target-users) • [🛠️ **How to Use**](#️-how-to-use) • [🧰 **Tech Stack**](#-tech-stack)

</div>

---

## 🎯 Why CleanFrame?

Whether you edit AI-generated graphics, clean up your own exported clips, or prep corner-stamped assets before publishing, you shouldn't have to:
- ❌ Sign up or enter an email just to download one cleaned image or video
- ❌ Hit annoying daily limits or pay monthly subscriptions
- ❌ Upload personal media to third-party servers

With **CleanFrame**, every pixel is processed right on your own computer using the HTML5 `<canvas>` and `MediaRecorder` APIs.

---

## 🧑‍🎨 Target Users

| User | How CleanFrame Helps |
| :--- | :--- |
| **YouTubers & Reels Creators** | Clean corner stamps from your own AI-generated images/clips right in the browser, or copy exact `x, y, w, h` coordinates for lossless FFmpeg video cleanup |
| **Designers & Editors** | Paint irregular logos with the brush mask, tune blend softness, and inspect details at **2× zoom** with the interactive Before/After slider |
| **Everyday Users** | Remove small corner marks from your own PNG/JPG/WebP images and MP4/WebM/MOV videos with zero installation |
| **Developers & Power Users** | Generate ready-to-run local `ffmpeg delogo` CLI commands instead of guessing pixel coordinates by hand |

---

## ✨ Features

- 🔒 **100% Local & Zero-Upload** — All image and video processing happens in browser memory; nothing ever leaves your device
- ▭ **Multi-Box & Brush Masking** — Draw tight rectangle boxes or paint irregular shapes with adjustable brush size, snapshot **Undo (`Ctrl+Z`)**, and **Clear**
- 🎚️ **Blend Softness & Edge Feathering** — Adjust diffusion passes (`5–40`) with Gaussian-feathered edges so gradients blend smoothly without harsh seams
- 🎬 **In-Browser Video Cleaning + FFmpeg Helper** — Clean videos directly in your browser (exported as `.webm` with live progress) or copy a one-line local `ffmpeg delogo` command for lossless rendering
- 🔀 **Interactive Before / After Slider & 2× Zoom** — Drag the split divider and toggle **2× pannable zoom** to inspect cleaned pixels before exporting
- 📦 **Multi-Format Export (`PNG`, `WebP`, `JPG`)** — Choose lossless PNG or compressed WebP/JPG with a quality slider, live file-size readout, and automatic EXIF metadata stripping
- 🎨 **Light / Mid-Slate / Dark Studio Themes** — Switch between calibrated Mid-Slate Studio (with transparency checkerboard), Light, and Dark modes with saved preferences

---

## 📸 Before & After

<table>
  <tr>
    <th width="50%" align="center">Before (Original)</th>
    <th width="50%" align="center">After (Cleaned)</th>
  </tr>
  <tr>
    <td width="50%"><img src="before.png" alt="Before" width="100%" /></td>
    <td width="50%"><img src="after.png" alt="After" width="100%" /></td>
  </tr>
</table>

---

## 🛠️ How to Use

### Option 1 — Use Online (No Download)
1. Open **[pranavpanjabi.github.io/CleanFrame](https://github.io)**
2. Drag & drop your image (`PNG`, `JPG`, `WebP`) or video (`MP4`, `WebM`, `MOV`)
3. Draw a **Box** or paint with the **Brush** over the watermark and adjust **Blend Softness**
4. Click **Remove Watermark** (or **Process Video in Browser** / **Copy FFmpeg Command** for videos)
5. Inspect with the **Before / After** slider (and **2× Zoom**), pick `PNG`, `WebP`, or `JPG`, and download

### Option 2 — Run Offline on Your Computer
1. Download `index.html` from this repository
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox — no Python, Node, or server required

### Optional: Running the Copied Video Command Locally with FFmpeg
For lossless/high-bitrate MP4 rendering, copy the generated command from video mode and run it locally with [FFmpeg](https://ffmpeg.org):
```bash
ffmpeg -i "my_video.mp4" -vf "delogo=x=10:y=10:w=120:h=45" -c:v libx264 -crf 20 -c:a copy "my_video_cleaned.mp4"
```

---

## ⚠️ Honest Notes & Limitations

- **Best suited for:** Solid, plain, or lightly textured corner watermarks, timestamps, and logos.
- **Limitations:** Because cleanup runs locally via multi-pass neighbor diffusion (no heavy cloud GPU model), complex textures, detailed faces, or busy moving video backgrounds may show soft blending.
- **Browser video export:** In-browser video processing outputs `.webm` via `MediaRecorder`; use the built-in **Copy FFmpeg Command** button when you need `.mp4` with original audio preserved.
- **Permission reminder:** Only edit media you own or have permission to modify.

---

## 🧰 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5 Canvas](https://shields.io)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)

| Technology | Purpose |
| :--- | :--- |
| **HTML5 / CSS3** | Single-file layout, `[data-theme]` Light/Mid-Slate/Dark studio themes, and checkerboard stage |
| **Vanilla JavaScript** | File handling, pointer drawing, snapshot undo history, and split-slider/zoom controls |
| **Canvas 2D & MediaRecorder APIs** | Client-side feathered mask diffusion, frame-by-frame video cleaning, and multi-format export |
| **FFmpeg (`delogo`)** | Local CLI video watermark removal command generation |

---

## 👤 Author & Links

<div align="center">

Built by **Pranavkumar Panjabi**

[![Portfolio](https://shields.io)](https://github.io)
[![GitHub](https://img.shields.io/badge/GitHub-PRANAVPANJABI-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com)

<br />

**If CleanFrame saved you time, please consider giving it a ⭐ star — it helps others find the tool!**

</div>
