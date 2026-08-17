# Booking System

Portfolio-ready booking application demo built with React + TypeScript + Tailwind CSS on the frontend and FastAPI + SQLite on the backend.

## Run

### Backend
```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

API: http://localhost:8000
Docs: http://localhost:8000/docs

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal.

## Demo accounts
- Admin: admin@demo.com / admin123
- User: user@demo.com / user123

The backend uses SQLite by default so the project works immediately without PostgreSQL. The architecture is ready to migrate to PostgreSQL later.
