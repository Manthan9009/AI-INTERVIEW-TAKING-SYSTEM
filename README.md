# AI Interview Taking System

An end-to-end automated technical interview and resume analysis platform combining a **React + Vite** frontend, a **Node.js / Express + MongoDB** session & upload gateway, and a **Django REST Framework + Google Gemini AI** interview microservice with **Sarvam AI** voice synthesis/transcription support.

---

## Key Features

- **Automated Resume Analysis (`/api/upload-resume` → `/analyze-resume`):** Extracts text from PDF and DOCX resumes (`PyPDF2`, `python-docx`) and generates structured skill, experience, and project profiles using **Gemini (`gemini-1.5-flash`)**.
- **Adaptive Technical Interview Engine (`/api/start-interview`, `/api/submit-answer`):** Generates role-, difficulty-, and resume-tailored interview questions, scores answers with real-time AI feedback, and adapts follow-up questions.
- **Voice Interaction (`Sarvam AI` + Browser Fallback):** Text-to-Speech (`/api/text-to-speech`) and Speech-to-Text (`/api/speech-to-text`) powered by Sarvam AI (`bulbul:v1`, `saarika:v2.5`), with automatic browser speech synthesis fallback when `SARVAM_API_KEY` is omitted.
- **Session Auth & Interview History (`/api/auth/*`, `/api/user/interviews`):** Session-backed user registration/login stored in MongoDB (`connect-mongo`), interview progress persistence, and detailed post-interview results (`/api/interview-results/:sessionId`).

---

## Architecture & Project Structure

```text
├── server.js                      # Express 5 API gateway, auth, Multer uploads & Sarvam TTS/STT
├── package.json                   # Node backend dependencies
├── .env.example                   # Express environment template
├── uploads/                       # Runtime upload folder (ignored in Git)
├── djangoaiservice/
│   ├── manage.py
│   ├── requirements.txt           # Python dependencies
│   ├── .env.example               # Django/Gemini environment template
│   ├── djangoaiservice/           # Django 5.2 project config
│   └── interview_ai/              # ResumeAnalyzer, AIInterviewer, models & DRF endpoints
└── frontend/
    ├── src/routes/                # ResumeAnalysisPage, InterviewDetailsPage, ServicesPage, etc.
    ├── src/components/            # Header, Footer
    └── package.json               # React 19 + Vite + Tailwind CSS
```

---

## Getting Started

### Prerequisites
- **Node.js** 18+ & npm
- **Python** 3.11+
- **MongoDB** connection URI
- **Google Gemini API Key** (and optional **Sarvam AI API Key** for voice TTS/STT)

### 1. Configure Environment Variables

- **Express Gateway (`.env` at repo root):**
  ```bash
  cp .env.example .env
  # Set MONGO_URI, SESSION_SECRET, PORT=5000, and optional SARVAM_API_KEY
  ```
- **Django AI Service (`djangoaiservice/.env`):**
  ```bash
  cp djangoaiservice/.env.example djangoaiservice/.env
  # Set GEMINI_API_KEY and DJANGO_SECRET_KEY
  ```

### 2. Run the Django AI Microservice (`port 8000`)

```bash
cd djangoaiservice
python -m venv .venv
# Activate venv (Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8000
```

### 3. Run the Express Gateway (`port 5000`)

```bash
npm install
npm run dev
```

### 4. Run the React Frontend (`port 5173`)

```bash
cd frontend
npm install
npm run dev
```

---

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS, React Router, Lucide Icons
- **Gateway & Auth:** Node.js, Express 5, MongoDB, Mongoose, `connect-mongo`, Multer, Bcrypt
- **AI & Document Service:** Python, Django 5.2, Django REST Framework, Google Gemini (`google-generativeai`), `PyPDF2`, `python-docx`, Sarvam AI TTS/STT
