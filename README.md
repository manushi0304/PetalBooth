# Petal Booth 🌸✨

A cute, privacy-focused, fully client-side web photobooth application! Take 4-frame photo strips, apply gorgeous filters, pick custom frames, and decorate with drag-and-drop stickers. Everything happens directly in your browser without ever hitting a server.

## ✨ Features

- **🔒 100% Private & Secure**: Zero server uploads. All camera processing and image rendering happens entirely locally in your browser using the HTML5 Canvas API.
- **📱 Fully Responsive**: Designed for both desktop webcams and mobile device cameras. Optimized touch targets and responsive layouts.
- **🎀 Custom Frames**: Browse a massive library of cute frames (Dreamy, Natural, Classic, Fun) or click "Upload your own frame" to drop in a custom transparent PNG overlay!
- **🎨 Filters & Backgrounds**: Apply Instagram-style color filters (Vintage film, B&W, Golden Hour, Pastel) and pick matching strip background colors dynamically.
- **✨ Drag-and-Drop Decor**: Add your own little `.png` sticker decorations freely around your photo strip. Move them, resize them, and layer them perfectly.
- **✍️ Custom Text Input**: Write a date or cute caption natively onto the bottom of the strip with customizable designer fonts and colors.
- **💾 One-Click Export**: Save your final composite directly as a high-quality `.jpg` instantly (with all stickers fully flattened!).

## 🚀 How to Run

Because this project is built using strictly vanilla web standards (HTML, CSS, JS), you do not need any package managers or build steps!

1. **Local Server (Recommended)**: Web browsers heavily restrict webcam access (the `MediaDevices` API) for security reasons. To use the camera, you **must** serve the app over `localhost` or `HTTPS`.
   - **Using Python**:
     ```bash
     python -m http.server 8000
     ```
     Then open `http://localhost:8000/index.html` in your browser.
   - **Using VS Code**: Install the "Live Server" extension, right-click `index.html`, and select "Open with Live Server".

2. **File Upload Mode**: If you just want to upload existing photos from your device (bypassing the live webcam), you can simply double-click `index.html` to open it as a local file!

## 🛠️ Built With

- **HTML5 Canvas** (for photo composition, composite layer flattening, and image manipulation)
- **MediaDevices API** (for webcam streaming)
- **Vanilla CSS3** (CSS Grid, Flexbox, custom `@media` queries and CSS Variables)
- **Vanilla JavaScript** (No external libraries, React, or jQuery dependencies!)
- **Google Fonts** (for the beautiful typography options)

## 🎨 Customizing the Code

If you want to add your own pre-defined frames or stickers into the source code, open `index.html` and look for:
- `FRAME_CATEGORIES` and `FRAME_DEFS` around line ~1500 to structure your own built-in overlays.
- The `btn-download` event listener directly exports the finalized `#exportCv` off-screen canvas if you ever need to tweak export resolutions.

Enjoy your cute photos! 💕
