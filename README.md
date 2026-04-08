# HireLens-AI

AI-powered resume analysis and job matching platform that identifies skill gaps and provides actionable career insights.

---

## Overview

HireLens-AI is an intelligent system that analyzes resumes against job descriptions using NLP and embedding models. It helps users understand how well they match a role, what skills they lack, and how to improve their profile. This project simulates a real-world AI hiring assistant by combining resume parsing, job requirement extraction, and semantic matching.

---

## Key Features

* Resume parsing (PDF and DOCX support)
* Job description analysis
* Skill extraction using NLP
* Semantic matching using sentence-transformers
* Skill gap analysis
* AI-powered matching engine
* Career improvement insights

---

## Tech Stack

### Backend

* FastAPI
* Python
* SQLAlchemy
* Sentence-Transformers
* Groq API

### Frontend

* React.js
* Vite
* CSS

### Other Tools

* pdfplumber
* python-docx

---

## Installation and Setup

### Clone the repository

```bash
git clone https://github.com/mdasharaf07/HireLens-AI.git
cd HireLens-AI
```

---

### Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///./test.db
```

Run backend:

```bash
uvicorn main:app --reload
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Usage

1. Upload a resume (PDF or DOCX)
2. Paste a job description
3. Run analysis
4. View match score, skill gaps, and suggestions

---

## Project Structure

```bash
HireLens-AI/
│
├── backend/
│   ├── routers/
│   ├── services/
│   ├── models/
│   └── main.py
│
├── frontend/
│   ├── src/
│   ├── components/
│   └── pages/
│
└── reference/
```

---

## Environment Variables

| Variable     | Description                |
| ------------ | -------------------------- |
| GROQ_API_KEY | API key for LLM processing |
| DATABASE_URL | Database connection string |

---

## Notes

* Do not commit `.env` files
* Use `.env.example` for placeholders only
* Rotate API keys if exposed

---

## Future Improvements

* Authentication system
* Resume editor with AI suggestions
* Job recommendation system
* Dashboard analytics
* Deployment with Docker and cloud platforms

---

## Contributing

Contributions are welcome. Fork the repository and submit a pull request.
