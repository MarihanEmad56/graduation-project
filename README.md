# Sportive — AI Sports Performance and Career Platform

Sportive is my graduation project for the Faculty of Computers and Data Science, Alexandria University. It is a web platform where athletes build a profile, get help with training and nutrition, and connect with sports clubs. Clubs use the same platform to review athletes and their applications, and an admin area manages users and clubs.

The project has three parts:

- a React frontend,
- a main FastAPI backend that holds the data and the analysis code,
- a second FastAPI service that runs a multi-agent chatbot for sports medicine, app guidance and CV feedback.

## What it does

A player signs up, fills in a profile (age, weight, height, sport, position, city, match stats) and then has:

- **Exercise coach** — upload a video of an exercise (squat, push-up, bicep curl, jumping jack and others). The backend tracks body landmarks with MediaPipe, counts reps, separates good reps from bad ones using joint-angle rules for that exercise, and returns a score with spoken feedback. The same counting also runs live from the webcam in the browser.
- **Nutrition plan** — a trained Keras model predicts calorie and macro targets from the profile, then a food database builds a daily and weekly plan with meals and a matching exercise plan. The plan is saved so the player can open it again.
- **CV analysis** — upload a CV as PDF or DOCX. It is parsed (spaCy plus rules) and scored against a club's requirements document: skills met, achievements, physical data. The player sees the score before applying.
- **Clubs and applications** — browse clubs, apply to one, follow the status of each application, receive offers from clubs, and accept or decline them.
- **Jobs** — a board of job offers created and listed through the API.
- **Notifications** — in-app notifications when an application or an offer changes.
- **Chatbot** — a sports-medicine assistant that answers from a medical knowledge base and cites what it used, an assistant that explains how the app works, and a mode that reads an uploaded CV or PDF and gives athletic-profile feedback.

A club account gets a dashboard: the list of athletes, the applications received with their CV score, the club requirements document used as the comparison base, offers sent to players, and the players currently in the club.

An admin account gets platform stats and growth numbers, the user list (edit and delete), club creation, and adding or removing players from a club.

## How the pieces fit

```
React frontend (port 3000)
   |-- axios  ->  main backend (port 8000)   profiles, clubs, nutrition, CV, videos, jobs
   |-- fetch  ->  chatbot service (port 8001) chat, app guide, CV feedback
                        |
                        |-- Pinecone (medical knowledge base)
                        |-- Groq (chat model)
                        |-- Redis + Celery worker (CV analysis tasks)
```

The main backend talks to PostgreSQL through SQLAlchemy and keeps uploaded files and generated audio on disk. The chatbot service is separate because it loads an embedding model and a LangGraph graph at startup, which is heavy enough to run on its own port. The frontend calls both directly, with the base URLs set in `src/services/api.js` and `src/services/chatbotService.js`.

## Tech stack

| Layer | What is used |
| --- | --- |
| Frontend | React 19 (Create React App), react-router-dom, axios, MediaPipe pose and drawing utils, react-media-recorder, Plotly |
| Main backend | FastAPI, SQLAlchemy 2, PostgreSQL (psycopg2), JWT (python-jose), bcrypt, TensorFlow/Keras, scikit-learn, pandas, OpenCV, MediaPipe, spaCy, pdfplumber, python-docx, edge-tts, Groq |
| Chatbot service | FastAPI, LangGraph, LangChain, Groq (llama-3.3-70b-versatile), Pinecone, HuggingFace embeddings (BAAI/bge-large-en-v1.5), cross-encoder reranker, Celery, Redis, pypdf, Docling |
| Data | PostgreSQL for app data, Pinecone for the medical knowledge base, local files for uploaded videos and generated audio |

## Project structure

```
graduation-project/
├── commands                        # the two run commands I use locally
├── smart-sports-backend/
│   ├── app/
│   │   ├── core/                   # settings, JWT and password helpers, auth dependencies
│   │   ├── models/                 # users, clubs, club requirements, CV applications,
│   │   │                           # job offers, notifications, nutrition plans, videos
│   │   ├── routers/                # auth, videos, admin, nutrition, cv, exercise,
│   │   │                           # club dashboard, notifications, jobs
│   │   ├── schemas/                # request and response models
│   │   ├── services/               # auth, CV scoring, nutrition planning, exercise analysis
│   │   ├── infrastructure/ml_models/
│   │   │                           # nutrition_model.h5, scaler.pkl, feature_columns.pkl,
│   │   │                           # ingredients_with_category.csv
│   │   ├── database.py             # engine, session, Base
│   │   └── main.py                 # app, CORS, static files, routers
│   ├── chatbot_backend/
│   │   ├── app/
│   │   │   ├── api/chat.py         # chat and file upload endpoints
│   │   │   ├── nodes/              # supervisor, medical_rag, reviewer, guide, feedback
│   │   │   ├── tasks/              # Celery task for CV analysis
│   │   │   ├── graph.py            # LangGraph graph
│   │   │   └── config.py           # chatbot settings
│   │   ├── celery_app.py
│   │   ├── main.py                 # app on port 8001
│   │   └── requirements.txt
│   └── requirements.txt
└── smart-sports-frontend/
    ├── public/exercises/           # the demo videos shown in the exercise page
    └── src/
        ├── pages/                  # landing, login, register, dashboards, nutrition,
        │                           # jobs, exercise coach, chatbot, club dashboard
        ├── components/             # camera, live camera, chatbot widget, spider chart
        └── services/               # api.js, chatbotService.js
```

## Running it locally

**1. Clone the repository**

```bash
git clone https://github.com/MarihanEmad56/graduation-project.git
cd graduation-project
```

**2. Install what the project needs**

- Python 3.10 or newer
- Node.js 18 or newer
- PostgreSQL running locally
- A Groq API key (free at console.groq.com) for the chatbot and the exercise feedback
- A Pinecone account and index for the chatbot's medical knowledge base

**3. Create the backend environment file**

Create a file named `.env` inside `smart-sports-backend/`. It is gitignored, so it is not in the repository:

```env
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/smart_sports
SECRET_KEY=replace-with-a-long-random-string
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
GROQ_API_KEY=your-groq-key
COLAB_NGROK_URL=
```

`DATABASE_URL` and `SECRET_KEY` are required, the app will not start without them. `COLAB_NGROK_URL` is optional and only used for the GPU endpoint described below.

**4. Install the backend dependencies**

```bash
cd smart-sports-backend
python -m venv venv
# Windows PowerShell
.\venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate
pip install -r requirements.txt
```

The requirements file pins `en_core_web_sm` to a wheel URL, so the spaCy model is installed in the same step.

**5. Run the main backend**

```bash
python -m uvicorn app.main:app --reload
```

It starts on `http://127.0.0.1:8000`. Open `http://127.0.0.1:8000/docs` for the API docs, or `/health` to check it is up. The database tables are created on the first start, and the `static/analyzed` folder for generated audio is created too.

**6. Set up and run the chatbot service**

It has its own environment file, `chatbot_backend/.env`:

```env
GROQ_API_KEY=your-groq-key
PINECONE_API_KEY=your-pinecone-key
REDIS_URL=redis://localhost:6379/0
```

Then:

```bash
cd chatbot_backend
python -m venv venv
.\venv\Scripts\Activate.ps1        # or: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --port 8001 --reload
```

It starts on `http://localhost:8001`, and the chat endpoints are under `/api`.

**7. Start the background worker (optional)**

The chatbot service has a Celery task for longer CV analysis. It needs Redis running, and it is only used when the task queue is used:

```bash
cd chatbot_backend
celery -A celery_app.celery_app worker --loglevel=info
```

**8. Run the frontend**

```bash
cd smart-sports-frontend
npm install
npm start
```

It opens on `http://localhost:3000`. The frontend expects the main backend on `127.0.0.1:8000` and the chatbot on `localhost:8001`; those two URLs are set at the top of `src/services/api.js` and `src/services/chatbotService.js` if you run them on other ports.

## Models and data

- **Nutrition** — `nutrition_model.h5` with `scaler.pkl` and `feature_columns.pkl` predict the macro targets; `ingredients_with_category.csv` is the food list the meal planner picks from. The plan is built in `app/services/advanced_nutrition_system.py`.
- **Exercise analysis** — MediaPipe pose landmarks and joint-angle ranges per exercise, in `app/services/exercise_analysis_service.py`. Voice feedback uses edge-tts. If `COLAB_NGROK_URL` is set, the service also calls that GPU endpoint to generate the feedback audio and text.
- **CV scoring** — spaCy plus pattern rules extract skills, achievements and physical data, then they are compared with the club's requirements.
- **Chatbot knowledge base** — a Pinecone index named `medical-sport-assistant` with eight namespaces: `gym&exercises`, `strength-conditioning`, `nutrition`, `foods&nutrition`, `physio_rehab`, `rehabilitation`, `football_warmups`, `gym_warmups`. Embeddings are `BAAI/bge-large-en-v1.5`, results are merged across namespaces and reranked with a cross-encoder. The app guide reads two more namespaces, `agent_guide_Q&A` and `assistant_user_guide`.
- **Chat model** — `llama-3.3-70b-versatile` through Groq for the supervisor, the RAG answer and the reviewer.

## Notes

- There are no database migrations. Tables are created with `Base.metadata.create_all` when the backend starts, so a schema change means dropping and recreating the tables.
- CORS in the main backend allows `http://localhost:3000` and `http://127.0.0.1:3000` only.
- `.env`, `venv`, `node_modules`, `uploads/`, `static/analyzed` and `__pycache__` are gitignored.
- The exercise videos in `public/exercises/` are only demo clips for the exercise page.
