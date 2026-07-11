# 🦅 PHOENIX: Next-Gen Voice & Vision Desktop AI Assistant

[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2018.0.0-brightgreen.svg)](https://nodejs.org/)
[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![Electron Version](https://img.shields.io/badge/electron-43.1.0-blueviolet.svg)](https://www.electronjs.org/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](#)
[![License: Private](https://img.shields.io/badge/license-private-red.svg)](#)

PHOENIX is an advanced, voice-and-vision-enabled desktop AI assistant powered by the **Gemini Live API** (`@google/genai`). It features a JARVIS-style local desktop control agent (written in Python FastAPI) and a premium, responsive sci-fi themed holographic interface (built with React, TailwindCSS, and Framer Motion). 

PHOENIX can see your screen in real time, listen for wake phrases, manage system windows/volume, execute custom Python scripts, automate browser activities, and maintain a persistent long-term memory dashboard.

---

## 🎨 Design & Interface Aesthetics
PHOENIX features a sleek, dark-mode cyberpunk control console designed to provide an immersive sci-fi experience:
* **Holographic Core Visualizer**: A canvas-based holographic core visualizer that reactively floats cosmic particles mapped to your cursor coordinates.
* **Audio Waveform Integration**: Real-time microphone audio visualizer representing your active speech.
* **State Machine & Emotion HUD**: Reactive state updates (Idle, Thinking, Talking) paired with micro-animations representing 12 distinct emotion modes (happy, excited, curious, thinking, proud, sad, confused, surprised, embarrassed, playful, etc.).
* **Memory & Settings Dashboards**: Modular settings pane to configure audio inputs, wake phrases, auto-start options, and view or edit long-term personal context.

---

## ⚙️ Core Capabilities

### 🎙️ 1. Multimodal Gemini Live Stream
* **Duplex Voice Chat**: Sub-second latency, continuous duplex voice-to-voice conversation over WebSockets.
* **Wake Word Engine**: Local listener waiting for voice wake phrases (e.g., *"Hey Phoenix"*) to activate.
* **Microphone Gating**: Built-in sensitivity tuning and device selection.

### 👁️ 2. Real-Time Screen Vision
* **Continuous Frame Streaming**: Captures and compresses your display stream to send light JPEG payloads to the Gemini Live API.
* **Toggleable Feeds**: Pause or disable visual input dynamically from the floating toolbar.

### 🖥️ 3. JARVIS-Style Desktop Control
The Node.js server bridges directly to a local Python FastAPI agent, exposing **52+ deep system tools**:
* **Application Control**: Open and close desktop applications (Notepad, VS Code, Google Chrome, Task Manager, Settings, and custom paths).
* **Website Navigation & Searching**: Quickly open URLs or search across Google, YouTube, GitHub, DuckDuckGo, and Bing.
* **Filesystem Access**: Create, read, search, rename, move, and safely delete files (which are sent to the Recycle Bin).
* **System Metrics & PC Control**:
  * Adjust system volume or mute states.
  * Query CPU, RAM, and disk utilization.
  * Monitor NVIDIA GPU utilization, VRAM, and GPU temperature.
  * Read screen text dynamically using OCR (Optical Character Recognition).
* **Coding Assistance**: Scaffold project folders, write code files in any language, and execute local Python scripts with captured execution logging.
* **Windows Registry Integration**: Manage Windows Auto-Start parameters on user login.

### 🌐 4. Playwright Browser Automation
* Exposes dedicated tools (`desktopBrowserOpen`, `desktopBrowserClick`, `desktopBrowserFillForm`, `desktopBrowserScroll`, etc.) to execute complex browser actions in headless or headed Chromium instances.

### 🧠 5. Long-Term Memory Dashboard
* **Dynamic Context Injection**: Automatically extracts traits, preferences, and details from your conversation.
* **Memory Management**: Dashboard view to add, edit, or delete items. System instructions are reformatted with these memories on every session start.

---

## 📐 System Architecture

```mermaid
graph TD
    subgraph Frontend [React App - Electron/Browser]
        UI[Holographic Visualizer UI]
        WM[Wake Word Detector]
        SC[Screen Frame Streamer]
    end

    subgraph Backend [Node.js Server - server.ts]
        NS[Express + WebSocket Server]
        MM[Memory Dashboard Manager]
        PM[Profile Manager]
    end

    subgraph DesktopAgent [Python Local Agent - FastAPI]
        FA[FastAPI Server on Port 8765]
        PH[pyautogui / pywin32 / psutil]
        PW[Playwright Headless Browser]
        TS[Tesseract OCR Screen Reader]
    end

    UI <-->|WebSocket Connection| NS
    SC -->|JPEG Frames| NS
    NS <-->|Gemini Live WebSocket Client| GL[Gemini Live API]
    NS <-->|HTTP POST /execute| FA
    FA <-->|OS Hooks| PH
    FA <-->|Browser Automation| PW
    FA <-->|Screen OCR| TS
    PH <-->|Hardware Controls| OS[Windows 10/11 Desktop]
```

---

## 🔒 Safety & Security Gates
* **Two-Step Power Actions**: High-risk actions (Shutdown, Restart, Sleep, Lock) require a single-use 60-second confirmation token. PHOENIX must verbally ask for your confirmation before executing.
* **Scoped File Operations**: File reads, writes, and searches are restricted to safe directories (Desktop, Documents, Downloads, Pictures, Music, Videos, and the project root) to prevent target corruption.
* **Recycle Bin Defaults**: File deletions are routed through `send2trash` instead of permanent system erasure.

---

## 🚀 Setup & Installation

### 📋 Prerequisites
* **Node.js** (v18.0.0 or higher)
* **Python 3.11+** (Added to PATH)
* **Playwright Chromium**
* **Tesseract OCR** (Optional, required for screen-text parsing)

### 🔧 Local Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/<your-username>/phoenix-ai-assistant.git
   cd phoenix-ai-assistant
   ```

2. **Install Node.js Packages**
   ```bash
   npm install
   ```

3. **Install Python Agent Packages**
   Ensure Python 3.11+ is installed. Run:
   ```bash
   python -m pip install -r desktop_agent/requirements.txt
   ```

4. **Install Playwright Browser Drivers**
   ```bash
   python -m playwright install chromium
   ```

5. **(Optional) Configure Tesseract OCR**
   * Download the Tesseract installer from [UB-Mannheim/tesseract](https://github.com/UB-Mannheim/tesseract/wiki).
   * Install it to the default path: `C:\Program Files\Tesseract-OCR\`. PHOENIX will auto-detect the installation.

---

## ⚡ Running the Application

### 1. Windows Launchers (Recommended)
PHOENIX includes two pre-configured batch scripts that clean port allocations, verify daemon health, and start the app:
* **`start-phoenix.bat`**: Runs the Python agent and Node.js backend in active, visible terminal windows (great for dev debugging).
* **`start-phoenix-silent.bat`**: Runs both backends silently in the background (no console popups) and automatically launches the UI in your browser. (Used for Windows Startup integration).

### 2. Manual CLI Method
If you wish to run the components individually in separate terminals:

* **Terminal 1: Start the Python Agent**
  ```bash
  python -m desktop_agent.main
  ```
  *(Default port: `127.0.0.1:8765`)*

* **Terminal 2: Start the Node/Vite Dev Server**
  ```bash
  npm run dev
  ```
  *(Default port: `http://localhost:3000`)*

---

## 🔑 Onboarding & User Profiles
On your first launch:
1. You will be greeted by the **API Key Gate**.
2. Enter your **Gemini API Key** (alternatively, populate `GEMINI_API_KEY` inside `.env`).
3. Set your username, nickname, choose PHOENIX's theme color (Violet, Emerald, Celestial, Rose, Crimson, etc.), and complete the voice selections.
4. Your configurations are saved in the project root:
   * `user_profile.json`: Contains your profile information and encrypted API keys.
   * `settings.json`: Contains your auto-start preference, wake-phrase, sensitivity metrics, and visual toggles.
   * `memories.json`: Stores all long-term context gathered over time.

---

## 📦 Packaging & Distribution (Electron Build)

You can package PHOENIX into a production-grade, standalone Windows `.exe` desktop application that compiles its own Python runtime (no local Python installation required on the target machine):

1. **Build the Python Executable (PyInstaller)**
   Compile the FastAPI agent using PyInstaller:
   ```bash
   pyinstaller desktop_agent.spec
   ```
   This outputs the frozen agent package to `agent_dist/phoenix-agent`.

2. **Package the Electron Wrapper**
   Combine the bundled frontend, Node server, and compiled PyInstaller binary into a single setup installer:
   ```bash
   npm run dist
   ```
   The installer and portable executable will be placed in the `release/` directory.

---

## 👥 Authors & License
* **Author**: Manikanta (Boss)
* **Copyright**: Copyright © 2026 PHOENIX
* **License**: Private / Proprietary
