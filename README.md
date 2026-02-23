## AI Presentation Generator (Mini Project)

This is a minimal end-to-end AI Presentation Generator based on your HLD:

- **Backend**: Python FastAPI
- **Frontend**: React (bundled with Parcel)
- **Features (MVP)**:
  - Upload a document (PDF or text)
  - Extract text
  - Generate a simple outline (AI mock)
  - Display outline in the UI
  - (Service ready for basic PPT export)

### Project Structure (high level)

- `backend/` – FastAPI app (`app/main.py`, routes, services, `requirements.txt`)
- `frontend/` – React app (`src/App.jsx`, components, services, `package.json`, `public/index.html`)
- `storage/uploads/` – uploaded files (created automatically)
- `storage/exports/` – exported PPT files (created automatically)

### Run Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend will be at `http://localhost:8000`.

### Run Frontend

```bash
cd frontend
npm install
npm start
```

Frontend will be served on `http://localhost:3000` and will call the FastAPI backend.

