preview

![image](https://github.com/user-attachments/assets/9b24e339-e2d5-4d61-939b-9f5974034b4f)


# 🎬 Modern Custom Video Player

A lightweight, responsive, and fully customizable video player built using **HTML5**, **Vanilla JavaScript**, and **Tailwind CSS**. This repository includes two versions of the player, ranging from a thumbnail-focused layout to a sleek, modern interface with advanced controls.

## ✨ Features

Both versions of the player come with a robust set of features:

- **Custom UI:** Fully styled using Tailwind CSS (no default browser controls).
- **Playback Controls:** Play, Pause, Replay, and Seeking.
- **Volume Control:** Slider with Mute toggle logic.
- **Playback Speed:** Adjustable speeds (0.5x, 1x, 1.5x, 2x).
- **Quality Selector:** UI implementation for switching video quality (e.g., 720p, 1080p).
- **Picture-in-Picture (PiP):** Built-in support for floating video mode.
- **Keyboard Shortcuts:** Support for Spacebar (Play/Pause) and Arrow Keys (Volume).
- **Responsive Design:** Works seamlessly on desktop and mobile sizes.

### 📁 Version Differences

This repository contains two variations:

#### 1. `01.html` (Thumbnail Overlay Version)
- Features a **Click-to-Play Thumbnail** overlay before loading the video.
- Includes a **Hover Preview** feature on the progress bar (shows a thumbnail where you hover).
- Subtitle toggle button.

#### 2. `02.html` (Advanced Modern Version)
- Uses **Remix Icons** for a polished, modern look.
- Includes **Time Display** (Current Time / Total Duration).
- **Fullscreen** toggle support.
- sleek overlay controls that appear on hover.

## 🚀 Getting Started

### Prerequisites
You do not need to install any Node modules or backend servers. These files run directly in the browser. An internet connection is required to load Tailwind CSS and Remix Icons via CDN.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/modern-custom-video-player.git
   ```
2. Navigate to the project folder:
   ```bash
   cd modern-custom-video-player
   ```

### ⚠️ Configuration (Important)
The HTML files currently contain placeholder local paths (e.g., `F:/sadeepa 2/...`). **You must update these to point to your own video files.**

1. Open `01.html` or `02.html` in a code editor.
2. Locate the `<video>` tag and the `poster` image tag.
3. Replace the `src` attributes with a relative path to your video file or a public URL.

**Example Change:**

*Change this:*
```html
<video src="F:/videos/chat gpt.wmv" ...>
<img src="F:/images/thumbnail.png" ...>
```

*To this:*
```html
<video src="./assets/my-video.mp4" ...>
<img src="./assets/my-thumbnail.jpg" ...>
```

## 🎮 Usage

1. **Open the file:** Double-click `01.html` or `02.html` to open it in your web browser.
2. **Keyboard Controls:**
   - `Space`: Play / Pause
   - `Arrow Up`: Increase Volume
   - `Arrow Down`: Decrease Volume
3. **Quality Switching:** The quality selector in the UI is set up to handle logic. In `02.html`, modify the `videoSources` object in the script to provide actual URLs for different qualities.

## 🛠️ Technologies Used

- **HTML5 Video API:** For core media functionality.
- **Tailwind CSS:** For rapid, responsive styling (loaded via CDN).
- **JavaScript (ES6):** For player logic and event handling.
- **Remix Icons:** For scalable vector icons (used in Version 2).

## 🤝 Contributing

Contributions are welcome! If you want to add features like HLS streaming support, playlist functionality, or custom themes, feel free to fork the repo and submit a pull request.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
```
