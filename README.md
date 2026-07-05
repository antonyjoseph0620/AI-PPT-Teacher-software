# AI PPT Teacher 🎓

Transform any PowerPoint or PDF presentation into an interactive, AI-powered learning experience. 

AI PPT Teacher is a modern web application that automatically extracts content from your slides and generates AI explanations, interactive quizzes, automated voice narrations, flashcards, mind maps, and RAG-powered chat for students and professionals.

## 🚀 Features

- **Automated Processing**: Upload `.pptx` or `.pdf` files up to 100MB.
- **AI Explanations**: Multi-level learning (Simple, Detailed, Technical) with keyword extraction, code formatting, and formula rendering.
- **Interactive Quizzes**: Auto-generated Multiple Choice Questions based on slide concepts.
- **Voice Narration**: High-quality TTS integration (ElevenLabs/Azure ready).
- **RAG Chat**: Global chat to ask questions across all your presentation material.
- **Visual Learning**: Auto-generated Mind Maps and Flashcards.
- **Multilingual Support**: One-click translation of slide content.
- **Premium UI**: Built with Next.js 15, Tailwind CSS v4, and Framer Motion for a stunning glassmorphism design.

---

## 🏗️ Architecture

### Frontend (Next.js 15 App Router)
- **Framework**: React / Next.js 15
- **Styling**: Tailwind CSS v4 + Vanilla CSS Variables (Glassmorphism)
- **Icons**: Lucide React
- **Location**: `/frontend`

### Backend (FastAPI)
- **Framework**: FastAPI (Python 3.11+)
- **Database ORM**: Prisma Client Python
- **Parsing**: `python-pptx`, `PyPDF2`
- **AI Integrations**: OpenAI, Google Gemini
- **Location**: `/backend`

---

## 🛠️ Local Development Setup

### 1. Prerequisites
- Node.js 20+ (LTS)
- Python 3.11+
- Docker & Docker Compose (Optional, for running with DB)

### 2. Backend Setup
```bash
cd backend
python -m venv venv
# Activate venv:
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate

pip install -r requirements.txt
prisma generate

# Start the server (runs on http://localhost:8000)
uvicorn app.main:app --reload
```

### 3. Frontend Setup
```bash
cd frontend
npm install

# Start the dev server (runs on http://localhost:3000)
npm run dev
```

---

## 🐳 Docker Deployment

To run the entire stack (Frontend, Backend, and PostgreSQL) via Docker:

```bash
docker-compose up --build -d
```
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8000`
- API Docs: `http://localhost:8000/docs`

---

## 📚 API Specifications

The FastAPI backend provides Swagger documentation at `/docs`. Key endpoints include:

- `POST /api/upload` - Upload and parse presentations.
- `POST /api/ai/explain` - Generate Simple/Detailed/Technical explanations.
- `POST /api/ai/quiz` - Generate MCQ quizzes for a slide.
- `POST /api/ai/notes` - Generate lecture and revision notes.
- `POST /api/voice/synthesize` - Generate TTS audio blobs.
- `POST /api/chat/ask` - Chat with your uploaded documents using RAG.

---

## 📝 License
Proprietary / Closed Source. All rights reserved.
