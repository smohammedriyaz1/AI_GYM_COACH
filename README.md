# 🏋️ AI Real-Time Gym Coach

An AI-powered gym coach that watches you exercise through your webcam, tracks your body pose in real time, counts your reps, and gives live coaching feedback, all in the browser.

Built from scratch with **Python, Streamlit, MediaPipe, OpenCV and Groq LLMs**.

---

## 📌 Table of Contents

- [Features](#-features)
- [Demo](#-demo)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the App](#-running-the-app)
- [How It Works](#-how-it-works)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [Author](#-author)

---

## ✨ Features

- 🎥 **Real-time pose detection** from your webcam using MediaPipe
- 🔢 **Automatic rep counting** for supported exercises
- 📐 **Joint-angle analysis** to check your exercise form
- 🤖 **AI coaching feedback** powered by Groq LLMs
- 📊 **Live workout metrics** shown while you train
- 💾 **Workout history** saved locally in a database
- 🎨 **Custom UI** with your own styling and fonts

> Edit this list so it matches exactly what your app does.

---

## 🎬 Demo

> Add a screenshot or GIF here. Put the file in a `static/` or `assets/` folder and link it:

```markdown
![App Demo](static/demo.gif)
```

---

## 🛠 Tech Stack

| Area | Technology |
|------|------------|
| Language | Python 3.11 |
| Web UI | Streamlit |
| Live video | streamlit-webrtc, PyAV |
| Pose estimation | MediaPipe |
| Image processing | OpenCV, NumPy |
| AI feedback | Groq API |
| Storage | SQLite |

---

## 📁 Project Structure

```
AI-RealTime_GYM_Coach/
├── main.py                  # Streamlit entry point
├── core/                    # Core logic and shared utilities
├── detectors/               # Exercise detectors (rep counting, form checks)
├── ml_models/               # Pose model files
├── info/                    # Exercise information and content
├── static/                  # CSS, fonts, images
├── services/
│   ├── vision/              # Video processing and pose estimation
│   ├── tracking/            # Workout metrics and rep tracking
│   ├── persistence/         # Database access (SQLite)
│   └── ui/                  # Style and font loaders
├── requirements.txt         # Python dependencies
└── README.md
```

---

## ⚙️ Installation

### Prerequisites

- **Python 3.10 or 3.11** (64-bit)
- A **webcam**
- A free **Groq API key** from [console.groq.com](https://console.groq.com)
- **Windows only:** the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist). MediaPipe needs it to load.

### 1. Clone the repository

```bash
git clone https://github.com/smohammedriyaz1/AI_GYM_COACH.git
cd AI_GYM_COACH
```

### 2. Create a virtual environment

**Windows (Git Bash):**
```bash
python -m venv venv
source venv/Scripts/activate
```

**Windows (Command Prompt / PowerShell):**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If you need to install manually:

```bash
pip install "numpy<2" mediapipe==0.10.21
pip install streamlit streamlit-webrtc av groq pandas
```

---

## 🔑 Configuration

The app needs a Groq API key. **Never commit your key to GitHub.**

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_api_key_here
```

Or use Streamlit secrets by creating `.streamlit/secrets.toml`:

```toml
GROQ_API_KEY = "your_groq_api_key_here"
```

Both files are already listed in `.gitignore`.

---

## ▶️ Running the App

```bash
python -m streamlit run main.py
```

Then open the URL shown in the terminal (usually `http://localhost:8501`), allow camera access in your browser, choose an exercise, and start your workout.

> Use `python -m streamlit` rather than plain `streamlit`, so the app runs with the Python from your virtual environment.

---

## 🧠 How It Works

1. **Capture:** `streamlit-webrtc` streams webcam frames to the app.
2. **Pose detection:** each frame goes through MediaPipe to get body landmarks.
3. **Angle calculation:** joint angles (for example elbow, knee, hip) are computed from the landmarks.
4. **Rep counting:** a detector for each exercise tracks the up and down phases and counts completed reps.
5. **Feedback:** workout metrics are sent to a Groq LLM, which returns short coaching tips.
6. **Storage:** completed sessions are saved to the local SQLite database for history.

---

## 🩺 Troubleshooting

### `ImportError: DLL load failed while importing _framework_bindings`

This is a MediaPipe problem on Windows. Try these in order:

1. Install the **Microsoft Visual C++ Redistributable (x64)** and restart your PC.
2. Use a **clean virtual environment**, not your global Python.
3. Install compatible versions:
   ```bash
   pip install "numpy<2" mediapipe==0.10.21
   ```
4. Check that MediaPipe loads from the venv:
   ```bash
   python -c "import mediapipe as mp; print(mp.__version__, mp.__file__)"
   ```
   The path should contain `venv`.
5. Confirm your Python is 64-bit:
   ```bash
   python -c "import struct; print(struct.calcsize('P')*8)"
   ```

### Camera does not start

- Allow camera permission in your browser.
- Close other apps that use the webcam (Zoom, Teams).
- Try Chrome or Edge.

### `Could not find a version that satisfies the requirement mediapipe`

Your Python version may be unsupported. Use Python 3.10 or 3.11.

### Groq API errors

- Check that `GROQ_API_KEY` is set correctly.
- Check your internet connection and your Groq usage limits.

---

## 🗺 Roadmap

- [ ] Add more exercises
- [ ] Improve form-correction accuracy
- [ ] Add progress charts and weekly summaries
- [ ] Add voice feedback
- [ ] Deploy online

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 👩‍💻 Author
**Mohammed Riyaz**

- GitHub: [@smohammedriyaz1](https://github.com/smohammedriyaz1)
- LinkedIn: [[add your LinkedIn link here]](https://www.linkedin.com/in/s-mohammed-riyaz/)]

---

⭐ If you found this project useful, please give it a star!
