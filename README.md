# MindDrift

**A 3D guessing game driven by generative AI.** Think of an object, then answer the AI's questions by steering a car through decision zones. At the end, Gemini guesses the object and writes Three.js code on the fly to render it as a 3D scene.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%202.5%20Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

## How it plays

The player drives along a track. Each question is answered by the lane the car takes:

| Control | Answer |
|---|---|
| `A` / `←` | **No** (steer left) |
| `D` / `→` | **Yes** (steer right) |
| Stay in the middle | **Partly** |

After 15 answers the AI makes its guess and draws the object live in 3D. If the guess is wrong, it asks five new questions based on what it already knows.

## Features

- **Answer by driving:** questions are answered with the car, not the keyboard
- **Live 3D generation:** Gemini writes the Three.js code for its guess at runtime and the scene is rendered immediately
- **Adaptive follow-up:** a wrong guess triggers five new questions built on the previous answers
- **Answer cache:** confirmed guesses are stored, so the same answer set returns instantly next time
- **Physics:** car handling and the environment run on a physics engine

## How it works

```
/start-game       -> fixed set of 15 questions
   driving        -> answers are collected
/predict          -> 1. look up the cache
                     2. on a miss, Gemini guesses the object and generates Three.js code
/continue-game    -> wrong guess: 5 new questions from the current answers
/confirm-success  -> right guess: the result is written to the cache
```

## Tech stack

**Frontend:** vanilla JavaScript with ES modules and an import map (no build step), [Three.js](https://threejs.org/) for rendering, [cannon-es](https://github.com/pmndrs/cannon-es) for physics.

**Backend:** [FastAPI](https://fastapi.tiangolo.com/) and Uvicorn, Google Generative AI (`gemini-2.5-flash`), python-dotenv, a local database cache for predictions.

## Project structure

```
MindDrift/
├── backend/
│   ├── main.py              # FastAPI app and endpoints
│   ├── ai_manager.py        # Guessing and 3D code generation with Gemini
│   ├── db_manager.py        # Prediction cache
│   ├── questions_data.py    # The fixed 15 questions
│   ├── generated_pages/     # Generated 3D scenes (HTML)
│   └── requirements.txt
└── frontend/
    ├── index.html
    ├── style.css
    └── js/
        ├── main.js          # Game loop and UI
        ├── scene.js         # 3D scene, lighting, environment
        ├── car_controls.js  # Vehicle controls
        ├── api_client.js    # Backend communication
        └── audio_manager.js # Sound and music
```

## Getting started

**Requirements:** Python 3.10+ and a [Google Gemini API key](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/numanarif0/MindDrift.git
cd MindDrift/backend

python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
```

Create `backend/.env`:

```env
GEMINI_API_KEY=your_api_key_here
```

Start the backend (defaults to `http://localhost:8000`):

```bash
uvicorn main:app --reload
```

Serve the frontend over HTTP; opening `index.html` directly does not work with ES modules:

```bash
cd ../frontend
python -m http.server 5500
```

Then open `http://localhost:5500`. The VS Code Live Server extension works too.

## Team

Built as a three-person team project by [Numan Arif Deniz](https://github.com/numanarif0), [İsmail Yılmaz](https://github.com/ismailyilmazz) and [Emir Duha Nakişci](https://github.com/EmirDuha).
