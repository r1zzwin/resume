# MTCV - Modern AI Resume Analysis & Job Matching

MTCV is a full-stack application featuring a Next.js frontend and a Django backend, powered by Gemini AI for resume parsing and analysis.

## Project Structure
- `client/`: Next.js frontend application.
- `server/`: Django backend API.

---

## Getting Started

### 1. Start the Backend (Django)
Navigate to the `server` directory and run:

```powershell
cd server
..\.venv\Scripts\activate
python manage.py runserver
```

> **Note**: The server will start at [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

### 2. Start the Frontend (Next.js)
Navigate to the `client` directory and run:

```powershell
cd client
npm run dev
```

> **Note**: The website will be available at [http://localhost:3000/](http://localhost:3000/)

---

## Verification
- **Backend status**: Visit [http://127.0.0.1:8000/api/](http://127.0.0.1:8000/api/) to see the API root.
- **Resume Upload**: You should now be able to upload resumes and process them using the AI recruiter intelligence.

---

## Tech Stack
- **Frontend**: Next.js, TypeScript, Tailwind CSS
- **Backend**: Django, Django REST Framework, SQLite
- **AI**: Google Gemini API
