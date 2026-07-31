<div align="center">

# 🌀 Naruto Rasengan — Ultimate Jutsu & Production AI Emotion Engine

**Experience interactive Anime Jutsu spells & real-time 12-class AI Facial Expression Recognition directly in your web browser.**

[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](https://google.github.io/mediapipe/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-000000?style=for-the-badge&logo=audio&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](#-license)

<br/>

[Overview](#-overview) · [Features](#-features) · [Emotion Recognition Engine](#-production-facial-expression-recognition-pipeline) · [Jutsu System](#-hand-gesture--jutsu-system) · [Controls](#-controls) · [Setup](#-setup) · [Architecture](#-architecture--how-it-works) · [License](#-license)

</div>

---

## 📖 Overview

**Naruto Rasengan — Ultimate** is a futuristic, browser-native web application powered by **Google MediaPipe** and **Canvas2D/WebGL**. It offers two interactive modes:

1. ✋ **Hands Mode**: Track your hands in 3D space to summon elemental Chakra orbs, shoot energetic beams, charge power reserves, and trigger screen-shattering Barrage ultimate attacks.
2. 😊 **Face Mode**: A production-grade **12-Class AI Facial Expression Recognition System** complete with geometric biometric feature extraction, head-pose compensation (Pitch, Roll, Yaw), temporal smoothing, zero-flicker hysteresis, and a glassmorphic AI telemetry HUD.

---

## ✨ Features

- 🎭 **Production-Level 12 Emotion Classes**: Real-time detection for Happy, Neutral, Sad, Angry, Fear, Surprise, Disgust, Contempt, Anxiety, Tired, Confused, and Confident (+ low-confidence fallback).
- 📊 **Glassmorphic AI Dashboard**: Live HUD displaying primary emotion score (%), stability status, head pose telemetry, face quality indicators, and multi-emotion probability bars.
- 📐 **Pose-Compensated Biometrics**: Unrotates landmarks across 3D Pitch/Roll/Yaw angles to compute invariant EAR, MAR, brow furrow, and lip curvature metrics.
- 🌀 **4 Elemental Chakra Natures**: Switch between **Rasengan** (Wind), **Chidori** (Lightning), **Fireball** (Fire), and **Amaterasu** (Blaze).
- 🔊 **Synthesized Web Audio Engine**: Custom real-time audio synthesizer emitting spatial pitch bends and sound cues for jutsu charges, impacts, beams, and emotion transitions.
- 🔒 **100% On-Device & Private**: All computer vision runs locally via WebGL/WASM in your browser. No video streams or data ever leave your machine.
- ⚡ **Zero Dependencies / Build Step**: Native ES6 single-page architecture loaded via CDN.

---

## 🎭 Production Facial Expression Recognition Pipeline

The facial recognition system uses a 4-stage pipeline that computes normalized 3D facial geometry to classify 12 distinct emotions with high confidence and zero flickering.

```text
Input Frame
   │
   ▼
[Stage 1: MediaPipe Face Mesh] ──▶ 468/478 3D Landmarks & Iris Tracking
   │
   ▼
[Stage 2: Feature Extraction & Pose Compensation]
   ├── Head Pose (Pitch, Roll, Yaw) Coordinate Unrotation
   ├── Eye Aspect Ratio (EAR) & Blink Rate
   ├── Mouth Aspect Ratio (MAR) & Jaw Openness
   ├── Eyebrow Raise (Avg & Asymmetrical Slant)
   ├── Brow Furrow Distance & Nose Wrinkle Index
   └── Lip Corner Curvature (Smile/Frown) & Asymmetry
   │
   ▼
[Stage 3: Softmax Emotion Classifier] ──▶ Temperature Scaling (T = 0.65) over 12 Classes
   │
   ▼
[Stage 4: Temporal Smoothing & Hysteresis Lock]
   ├── 15-Frame Rolling Window & EMA Smoothing (α = 0.25)
   ├── 4-Frame Hysteresis Lock (Prevents Flickering)
   └── Confidence Filtering (< 45% → "Analyzing...")
   │
   ▼
[Glassmorphic AI Telemetry Dashboard & Canvas Visual Synthesis]
```

### 🏆 Supported Emotion Classes & Visual Effects

| Emotion | Emoji | Color Theme | Visual & Particle Effects | Synthesized Audio |
|---|:---:|---|---|---|
| **Happy** | 😀 | Green (`#10B981`) | Golden sunburst rays + rising sparkles | Upward major arpeggio |
| **Neutral** | 😐 | Slate (`#64748B`) | Calm floating ambient aura | Neutral hum |
| **Sad** | 😢 | Blue (`#3B82F6`) | Vertical rain streaks & chin tear drips | Downward sine slide |
| **Angry** | 😠 | Red (`#EF4444`) | Radiant flame crown + red screen pulse | Low sawtooth growl |
| **Fear** | 😨 | Orange (`#F97316`) | Trembling shockwave rings & dark sparks | Tremor frequency sweep |
| **Surprise** | 😮 | Purple (`#A855F7`) | Expanding shockwave rings & lightning rays | High square chirp |
| **Disgust** | 🤢 | Dark Green (`#15803D`) | Toxic green haze mist cloud | Low triangle drop |
| **Contempt** | 😒 | Lavender (`#C084FC`) | Smug horizontal laser glint | Two-note pitch bend |
| **Anxiety** | 😰 | Cyan (`#06B6D4`) | High-speed electric cyan jitter | Rapid flutter sweep |
| **Tired** | 😴 | Indigo (`#475569`) | Floating Zzz bubbles & misty vapor | Descending lowpass sweep |
| **Confused** | 🤔 | Amber (`#F59E0B`) | Orbiting amber question query dots | Alternating query chime |
| **Confident** | 😎 | Gold (`#EAB308`) | Radiating golden halo crown | Triumphant harmonic chord |
| *Analyzing* | 🔎 | Gray (`#94A3B8`) | Low-confidence fallback state | Subtle pulse |

---

## ✋ Hand Gesture & Jutsu System

In **Hands Mode**, MediaPipe tracks 21 hand landmarks per hand to identify gestures and trigger chakra spells.

### 📜 Jutsu Gestures & Controls

| Gesture | Hand Shape | In-Game Action | Visual Effect |
|---|:---:|---|---|
| ✋ **Open Palm** | All fingers extended | **Attack / Orb** | Spawns elemental orb above palm with particle vortex |
| ✊ **Fist** | All fingers closed | **Charge Power** | Charges fist energy, builds global power meter |
| ☝️ **Point** | Index extended | **Chakra Beam** | Fires continuous directional beam from fingertip |
| ✌️ **Peace Sign** | Index + Middle extended | **Switch Nature** | Cycles through Rasengan 🌀, Chidori ⚡, Fireball 🔥, Amaterasu 🌑 |
| 🤲 **Both Palms Open** | Dual open palms | **Barrage Ultimate** | Triggers screen shake, flash wave, and multi-particle barrage |

---

## 🎛️ Controls

| Key / Action | Command / Function |
|---|---|
| `Tab` | Switch between **Hands Mode** ✋ and **Face Mode** 😊 |
| `1` | Switch Nature to **Rasengan (Wind)** 🌀 |
| `2` | Switch Nature to **Chidori (Lightning)** ⚡ |
| `3` | Switch Nature to **Fireball (Fire)** 🔥 |
| `4` | Switch Nature to **Amaterasu (Blaze)** 🌑 |
| **Mouse Click** | Initialize Web Audio Context (on start screen) |

---

## 🚀 Setup

### Requirements
- Any modern WebGL-compatible web browser (Chrome, Edge, Firefox, Safari, Brave).
- A connected webcam.

### Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/naruto-rasengan.git
   cd naruto-rasengan
   ```

2. **Serve the project via a local HTTP server:**
   ```bash
   # Option A: Python 3
   python -m http.server 8000

   # Option B: Node.js / npx
   npx serve .
   ```

3. **Open in browser:**
   Navigate to `http://localhost:8000` and grant camera permissions when prompted.

> **Note:** Browsers block webcam access (`getUserMedia`) on raw `file://` URLs. Always run via `http://localhost` or an HTTPS origin.

---

## 📁 Project Structure

```
naruto-rasengan/
├── assets/
│   └── rasengan.mp4      # Elemental orb video texture
├── index.html            # Complete application (UI, CSS styles, AI pipeline, WebGL renderers)
├── .gitignore            # Git exclusion rules
└── README.md             # Project documentation
```

---

## ⚙️ Technical Customization & Tuning

Key tunable parameters in [`index.html`](index.html):

| Parameter | Location | Default | Description |
|---|---|---|---|
| Temperature Scaling | `T` in `classifyExpression` | `0.65` | Lower = sharper emotion probabilities; Higher = softer distribution |
| EMA Alpha | `alpha` in `classifyExpression` | `0.25` | Temporal smoothing factor (0.01 - 1.0) |
| Confidence Threshold | `maxProb < 0.45` | `0.45` | Minimum probability score required before fallback to "Analyzing..." |
| Hysteresis Lock | `candidateFrames >= 4` | `4` | Consecutive frames required to switch emotion (prevents flickering) |
| Hand Confidence | `minDetectionConfidence` | `0.65` | MediaPipe hands confidence threshold |
| Face Confidence | `minDetectionConfidence` | `0.50` | MediaPipe face mesh confidence threshold |

---

## 🔒 Privacy & Performance

- **Zero Cloud Latency**: 100% local client-side processing using WebAssembly and WebGL execution pipelines.
- **Privacy First**: Video frames are processed strictly in GPU memory; no camera footage or facial biometric data is stored or transmitted.
- **60 FPS Rendering**: Smooth 60 FPS animation powered by `requestAnimationFrame` and optimized offscreen canvas buffers.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">
Made with ✨ and a lot of chakra.
</div>
