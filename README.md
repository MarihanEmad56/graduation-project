# Sportive - AI Sports Performance and Career Platform

Sportive is my graduation project for the Faculty of Computers and Data Science, Alexandria University. It is a web platform where athletes build a profile, get a nutrition and training plan, check their exercise form on camera, and connect with sports clubs. Clubs use the same platform to review athletes and their applications, and an admin area manages users and clubs.

## How it works, step by step

This is the player path, in the order the app takes them through it.

**1. The player enters their data.** Age, weight, height, gender, activity level, goal, sport, position, city and match stats, plus any injuries or conditions (back pain, knee or ankle injury, diabetes, hypertension and so on).

**2. They get a diet plan and a training plan.** A trained Keras model predicts the calorie and macro targets from that data, a food database builds a daily and weekly meal plan, and a separate planner builds the week of training from the goal (muscle gain, fat loss or maintenance). Injuries reduce or remove the parts of the plan they affect, and the page shows the tips for that goal. Both plans are saved so the player can open them again.

**3. Each training day lists its exercises.** Up to six per day, picked from five groups: upper body, lower body, core, cardio and full body, in the ratio that fits the goal.

**4. Every exercise has a demo video.** The exercise page plays a short clip of how to perform the movement before the player records their own set.

**5. The player does the exercise and the app checks it.** They either upload a video of the set or turn on the live camera. The backend tracks body landmarks with MediaPipe, counts the reps, and judges each rep against the joint-angle range for that exercise, so it separates good reps from bad ones. It returns the rep counts, the range of motion and spoken feedback that says what was done right and what to fix. The live camera mode does the same counting in the browser and sends the summary back for feedback.

**6. They upload a CV and get matched to clubs.** The CV is parsed (spaCy plus rules), scored against a club's requirements document (skills met, achievements, physical data), and the player sees the score before applying. Applications, offers and their status are tracked on the dashboard.

**7. The chatbot answers sports questions.** A sports-medicine assistant that answers from a medical knowledge base and cites what it used, an assistant that explains how the app works, and a mode that reads an uploaded CV or PDF and gives athletic-profile feedback.

## What each part does

The project is three services that run side by side, plus the club and admin views built on top of them.

**The React frontend.** The pages the player uses: register and login, the dashboard, the nutrition plan, the exercise coach, the jobs board and the chatbot. It also holds the camera components for recording a set and for the live pose tracking, and the two service files (`src/services/api.js` and `src/services/chatbotService.js`) that point the app at the two backends.

**The main FastAPI backend.** It holds the data and the analysis code: accounts and profiles, the nutrition and training planners, CV parsing and scoring, exercise video analysis, jobs, notifications, clubs and the admin endpoints. It talks to PostgreSQL through SQLAlchemy, and keeps uploaded videos and generated audio on disk.

**The chatbot service.** A second FastAPI app, on its own port. A LangGraph graph with a supervisor that routes each question to the medical retrieval node (Pinecone), the app guide, the CV and PDF feedback node or the reviewer. It uses Groq for the model, and a Celery task on Redis for the longer CV analysis. It runs separately because it loads an embedding model and the graph at startup.

**The club dashboard.** The list of athletes, the applications received with their CV score, the club requirements document used as the comparison base, offers sent to players, and the players currently in the club.

**The admin area.** Platform stats and growth numbers, the user list (edit and delete), club creation, and adding or removing players from a club.

Alongside those there is a jobs board where offers are created and listed, and in-app notifications when an application or an offer changes.

## How the pieces fit

```
React frontend (port 3000)
   |-- axios  ->  main backend (port 8000)   profiles, plans, clubs, CV, videos, jobs
   |-- fetch  ->  chatbot service (port 8001) chat, app guide, CV feedback
                        |
                        |-- Pinecone (medical knowledge base)
                        |-- Groq (chat model)
                        |-- Redis + Celery worker (CV analysis tasks)
```

The main backend talks to PostgreSQL through SQLAlchemy and keeps uploaded videos and generated audio on disk. The chatbot service is separate because it loads an embedding model and a LangGraph graph at startup, which is heavy enough to run on its own port. The frontend calls both directly, with the base URLs set in `src/services/api.js` and `src/services/chatbotService.js`.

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
│   │   ├── services/               # auth, CV scoring, nutrition and training planning,
│   │   │                           # exercise analysis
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
    ├── public/exercises/           # the demo clip for each exercise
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

- **Nutrition**: `nutrition_model.h5` with `scaler.pkl` and `feature_columns.pkl` predict the macro targets; `ingredients_with_category.csv` is the food list the meal planner picks from. Both the meal plan and the training plan are built in `app/services/advanced_nutrition_system.py`.
- **Training plan**: exercises are grouped by the joints they use (shoulder, elbow, knee, hip), then split into upper body, lower body, core, cardio and full body, and distributed across the week by goal. Each day keeps up to six exercises, and injuries in the profile cut the matching part of the plan.
- **Exercise analysis**: MediaPipe pose landmarks and joint-angle ranges per exercise, in `app/services/exercise_analysis_service.py`. The demo clips live in `public/exercises/` and are named after the exercise. Voice feedback uses edge-tts. If `COLAB_NGROK_URL` is set, the service also calls that GPU endpoint to generate the feedback audio and text.
- **CV scoring**: spaCy plus pattern rules extract skills, achievements and physical data, then they are compared with the club's requirements.
- **Chatbot knowledge base**: a Pinecone index named `medical-sport-assistant` with eight namespaces: `gym&exercises`, `strength-conditioning`, `nutrition`, `foods&nutrition`, `physio_rehab`, `rehabilitation`, `football_warmups`, `gym_warmups`. Embeddings are `BAAI/bge-large-en-v1.5`, results are merged across namespaces and reranked with a cross-encoder. The app guide reads two more namespaces, `agent_guide_Q&A` and `assistant_user_guide`.
- **Chat model**: `llama-3.3-70b-versatile` through Groq for the supervisor, the RAG answer and the reviewer.

## Notes

- There are no database migrations. Tables are created with `Base.metadata.create_all` when the backend starts, so a schema change means dropping and recreating the tables.
- CORS in the main backend allows `http://localhost:3000` and `http://127.0.0.1:3000` only.
- `.env`, `venv`, `node_modules`, `uploads/`, `static/analyzed` and `__pycache__` are gitignored.
- If an exercise has no clip in `public/exercises/`, the page shows "Demo video coming soon" in place of the video.
