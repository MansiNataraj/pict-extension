# PITC: Proactive Intelligent Translation Coach

A cross-cultural communication tool that coaches you before you hit send. It flags tone, politeness and hierarchy problems in a draft message, and offers a two-way speech translator that adjusts tone. Languages: Hindi, Tamil, Kannada, Arabic and English.

## Features
- **Pre-send text coach:** checks a draft for register, idiom, gender-agreement, hierarchy and cultural-sensitivity issues, then suggests formal, semi-formal and casual versions.
- **Voice coach:** push-to-talk speech translation between two speakers, with a choice of tone.
- **Chrome extension:** select text on any page to translate it.
- **Fallback:** uses Gemini in the cloud, or a local Ollama model if the cloud is unavailable.

## Stack
React + Vite (frontend), FastAPI (backend), Google Gemini, optional Ollama, browser Web Speech API.

## Run it
Backend:
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # add your GEMINI_API_KEY
uvicorn main:app --reload --port 8000
```
Frontend:
```bash
cd frontend
npm install
npm run dev
```
API docs are at http://localhost:8000/docs.

## License
MIT
