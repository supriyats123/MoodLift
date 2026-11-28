# 🎵 MoodLift: Mood-Based Music Recommender

> **Sadness to Smiles, One Song at a Time.**

### 🌐 [Open the live demo](https://moodlift-p219.onrender.com)

MoodLift recommends songs in six languages based on your mood. Choose a mood, describe it in chat, or use your camera in the local setup.

> **About the live demo:** Mood Selector and Chat Mode are available. Camera detection requires the full local setup. The demo runs on a free server, so the first visit after a break may take about a minute.

---

## ✨ Key Features

### 🎭 Mood Selector
- 8 moods: Happy, Sad, Energetic, Calm, Romantic, Motivated, Party, Focus
- 6 languages: English, Hindi, Telugu, Tamil, Malayalam, Kannada
- 1 to 50 recommendations, ranked by popularity
- Links that open each track in Spotify

### 💬 Chat Mode
- Keyword-based mood detection ("I'm feeling happy", "I'm sad")
- Picks up language requests ("Give me Hindi sad songs")
- Remembers up to 10 recent exchanges per session
- Understands follow-ups such as "more songs"

### 📷 Camera Mood Detection (local setup)
- Facial emotion analysis with DeepFace and OpenCV
- CLAHE image enhancement for difficult lighting
- Tries several face detectors if one fails
- Falls back to Calm when confidence is below 30%

### 🎨 Interface
- MoodLift logo and purple theme
- Greeting based on the time of day
- Dark and light themes
- Poppins font and responsive layout
- Music library statistics

---

## 💻 How to Use

| Mode | Steps |
|---|---|
| **Mood Selector** | Open the home page, choose a language and mood, then click **Get Recommendations** |
| **Chat** | Open `/chat-page` and type how you feel |
| **Camera** | On the chat page, click **Camera Mode**, allow access, then **Capture & Analyze** |

### Emotion Mapping

| Detected emotion | Music mood |
|---|---|
| 😊 Happy, 😮 Surprise | Happy |
| 😢 Sad | Sad |
| 😠 Angry | Energetic |
| 🤢 Disgust | Focus |
| 😐 Neutral, 😨 Fear | Calm |

---

## 🚀 Run Locally

**You need:** Python 3.11, Git, a modern browser, and a webcam for Camera Mode.

```bash
git clone https://github.com/supriyats123/MoodLift.git
cd MoodLift
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open **http://localhost:5000**. The first camera capture needs internet access to download the face-analysis models.

### Docker

```bash
docker compose up --build
```

---

## ☁️ Deploy on Render

This setup deploys the Mood Selector and Chat Mode.

| Setting | Value |
|---|---|
| Language | Python 3 |
| Build Command | `pip install -r backend/requirements.txt` |
| Start Command | `gunicorn app:app --bind 0.0.0.0:$PORT` |
| Environment variable | `PYTHON_VERSION=3.11.9` |

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Backend | Flask 3.0.3 |
| Data processing | Pandas 2.3.3, NumPy 2.2.6 |
| Computer vision | OpenCV 4.12.0 |
| Emotion detection | DeepFace 0.0.95 |
| Deep learning | TensorFlow 2.20.0, tf-keras |
| Frontend | HTML, CSS, JavaScript |
| Camera | Browser media API |
| Data storage | CSV files |
| Hosting | Render |

---

## 📊 Dataset

The app uses `data/spotify_mood_tracks_multilang.csv`, with **1,156 tracks** collected using the Spotify Web API.

| Language | Tracks | | Mood | Tracks |
|---|---|---|---|---|
| English | 246 | | Happy | 164 |
| Hindi | 205 | | Energetic | 151 |
| Tamil | 199 | | Sad | 150 |
| Telugu | 197 | | Focus | 146 |
| Kannada | 159 | | Calm | 145 |
| Malayalam | 150 | | Romantic | 145 |
| | | | Motivated | 133 |
| | | | Party | 122 |

---

## 📁 Project Structure

```
MoodLift/
├── app.py                   # Flask backend and endpoints
├── templates/
│   ├── index.html           # Mood selector
│   └── chat.html            # Chat and camera
├── static/
│   └── logo.png             # MoodLift logo
├── data/                    # Song datasets
├── notebooks/               # Data collection
├── backend/                 # Lightweight deployment requirements
├── frontend/                # Separate static frontend
├── requirements.txt         # Full dependencies
├── Dockerfile
└── docker-compose.yml
```

---

## 🔗 API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Mood selector page |
| `/chat-page` | GET | Chat and camera page |
| `/recommend` | POST | Songs by mood and language |
| `/chat` | POST | Mood detection from text |
| `/detect-emotion` | POST | Mood detection from a camera image |
| `/stats` | GET | Dataset statistics |

Example:

```bash
curl -X POST https://moodlift-p219.onrender.com/recommend \
  -H "Content-Type: application/json" \
  -d '{"mood": "Happy", "language": "English", "num_songs": 10}'
```

---

## 🔒 Privacy

- Camera images are sent to the Flask server for analysis. The app code does not save them.
- Chat history is held in server memory and cleared when the server restarts.

---

## 📝 Credits

- [DeepFace](https://github.com/serengil/deepface) for emotion analysis
- [OpenCV](https://opencv.org/), TensorFlow and Flask
- Spotify Web API for track information


## 🤝 Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/supriyats123/MoodLift/issues).

---

**Author:** [supriyats123](https://github.com/supriyats123)

**Last updated:** November 2026

🎶 **Enjoy MoodLift!**
