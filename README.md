# AI Real-Time Hand Tracking (MediaPipe)

A computer vision web application that performs real-time hand detection and landmark tracking directly in the browser. It uses Google's **MediaPipe Hands** solution to map 21 3D landmarks of a hand from a single camera frame.

![Badge](https://img.shields.io/badge/Status-Active-success)
![Badge](https://img.shields.io/badge/Tech-MediaPipe_Hands-blue)
![Badge](https://img.shields.io/badge/Language-JavaScript-yellow)

## ✨ Key Features

* **Real-time Detection:** High-performance tracking enabling fluid interaction.
* **21 Hand Landmarks:** Detects precise joint locations (knuckles, fingertips, wrist).
* **Multi-Hand Support:** Configured to track up to **2 hands** simultaneously.
* **Visual Feedback:** Draws the hand skeleton (green connectors) and joints (red points) over the video feed.
* **Privacy First:** All processing happens client-side (in your browser). No video data is sent to the cloud.

## 🚀 Installation & Usage

This project uses **ES Modules** and requires access to the **Webcam**. Due to browser security policies (CORS and Camera permissions), you **cannot** run this by simply double-clicking the HTML file. You must use a local server.

### Option 1: VS Code (Recommended)
1.  Install the **Live Server** extension in VS Code.
2.  Open `index.html`.
3.  Right-click the code and select **"Open with Live Server"**.

### Option 2: Python
If you have Python installed, run this in your terminal:
```bash
python -m http.server 8000
