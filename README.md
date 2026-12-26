<div align="center">

# âœ¨ CleanFrame

**Local, Zero-Upload Watermark Remover for Images & FFmpeg `delogo` Helper for Videos**

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-CleanFrame-00d4ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pranavpanjabi.github.io/CleanFrame/)
[![Status](https://img.shields.io/badge/STATUS-ACTIVE-34d399?style=for-the-badge)](#)
[![Privacy](https://img.shields.io/badge/PRIVACY-100%25_LOCAL-8b5cf6?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/LICENSE-MIT-fbbf24?style=for-the-badge)](#)

<p>
  Most online watermark removers force you to <strong>pay a subscription, create an account, or upload private files to unknown servers</strong>.<br />
  <strong>CleanFrame</strong> runs directly inside your browser â€” free, offline-friendly, no login, and zero uploads.
</p>

[ðŸš€ **Try Live Demo**](https://pranavpanjabi.github.io/CleanFrame/) â€¢ [âš¡ **Features**](#-features) â€¢ [ðŸ§‘â€ðŸŽ¨ **Who It's For**](#-who-its-for) â€¢ [ðŸ› ï¸ **How to Use**](#ï¸-how-to-use) â€¢ [ðŸ§° **Tech Stack**](#-tech-stack)

</div>

---

## ðŸŽ¯ Why CleanFrame?

Whether you edit AI-generated graphics, clean up your own exported clips, or prep corner-stamped assets before publishing, you shouldn't have to:
- âŒ Sign up or enter an email just to download one cleaned image
- âŒ Hit annoying daily limits or pay monthly subscriptions
- âŒ Upload personal images or videos to third-party servers

With **CleanFrame**, every pixel is processed right on your own computer using the HTML5 `<canvas>` API.

---

## ðŸ§‘â€ðŸŽ¨ Who It's For

| User | How CleanFrame Helps |
| :--- | :--- |
| **YouTubers & Reels Creators** | Quickly clean corner stamps from your own AI-generated images/thumbnails and grab exact `x, y, w, h` coordinates for FFmpeg video cleanup |
| **Designers & Editors** | Select irregular logos with the brush mask and compare before/after with an interactive split slider |
| **Everyday Users** | Remove small corner marks from your own generated PNG/JPG/WebP images directly in the browser with no install |
| **Developers & Power Users** | Generate ready-to-run local `ffmpeg delogo` commands instead of guessing pixel coordinates by hand |

---

## âœ¨ Features

- ðŸ”’ **Runs Locally in Browser** â€” Files stay on your device memory and are never uploaded anywhere
- â–­ **Multi-Box Rectangle Selection** â€” Draw one or multiple tight selection boxes over corner marks
- ðŸ–Œï¸ **Brush Mask Tool (Image Mode)** â€” Paint directly over irregular shapes with an adjustable brush size, plus Undo & Clear controls
- ðŸ”€ **Interactive Before / After Slider** â€” Drag the split divider to inspect the cleaned result before downloading
- ðŸ–¼ï¸ **Full-Resolution Lossless Export** â€” Pixels outside your selection remain untouched; exports directly as PNG
- ðŸŽ¬ **Video Frame & FFmpeg Helper** â€” Drop a video (MP4/MOV/WebM) to grab a frame, mark the exact coordinates, and copy a ready local `ffmpeg` command
- ðŸŒ™ **Clean Dark Glassmorphism UI** â€” Single self-contained HTML file with zero external build tools or servers needed

---
---

## ðŸ“¸ Before & After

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
---

## ðŸ› ï¸ How to Use

### Option 1 â€” Use Online (No Download)
1. Open **[pranavpanjabi.github.io/CleanFrame](https://pranavpanjabi.github.io/CleanFrame/)**
2. Drag & drop your image or video
3. Draw a **Box** or paint with the **Brush** over the watermark
4. Click **Remove Watermark** (for images) or **Generate FFmpeg Command** (for videos)
5. Inspect with the **Before / After** slider and click **Download Cleaned PNG**

### Option 2 â€” Run Offline on Your Computer
1. Download `index.html` from this repository
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox â€” no Python, Node, or server required

### Running the Copied Video Command Locally
When you drop a video, CleanFrame outputs a command like:
```bash
ffmpeg -i "my_video.mp4" -vf "delogo=x=10:y=10:w=120:h=45" -c:v libx264 -crf 20 -c:a copy "my_video_cleaned.mp4"
```
Run it in your terminal or command prompt (with [FFmpeg](https://ffmpeg.org/) installed) to clean the video locally while keeping the original video's audio untouched.

---

## âš ï¸ Honest Notes & Limitations

- **Best suited for:** Solid, plain, or lightly textured corner watermarks and logos.
- **Limitations:** Because image cleanup uses lightweight local neighbor-diffusion (no heavy cloud GPU model), complex textures, detailed faces, or busy moving backgrounds may show soft blending.
- **Permission reminder:** Only edit media you own or have permission to modify.

---

## ðŸ§° Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5 Canvas](https://img.shields.io/badge/Canvas_API-00d4ff?style=for-the-badge)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)

| Technology | Purpose |
| :--- | :--- |
| **HTML5 / CSS3** | Single-file layout and dark glassmorphism interface |
| **Vanilla JavaScript** | File handling, pointer drawing, state, and split-slider controls |
| **Canvas 2D API** | Client-side mask building, pixel diffusion fill, and PNG export |
| **FFmpeg (`delogo`)** | Local CLI video watermark removal command generation |

---

## ðŸ‘¤ Author & Links

<div align="center">

Built by **Pranavkumar Panjabi**

[![Portfolio](https://img.shields.io/badge/Portfolio-pranavpanjabi.github.io-00d4ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pranavpanjabi.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-PRANAVPANJABI-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PRANAVPANJABI)

<br />

**If CleanFrame saved you time, please consider giving it a â­ star â€” it helps others find the tool!**

</div>
