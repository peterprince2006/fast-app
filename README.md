# 📝 FastNotes App

A fullstack note-taking web application built with **FastAPI** (backend) and **Vite + React** (frontend). Users can register, log in, and manage their personal notes securely. The app features JWT-based authentication and a responsive UI.

---

## 🏗️ Tech Stack

### Backend (FastAPI)
- **FastAPI** – High-performance Python web framework
- **SQLAlchemy** – ORM for database models
- **JWT** – Token-based authentication
- **SQLite / PostgreSQL** – Configurable DB engine

### Frontend (Vite + React)
- **React** – Component-based UI
- **Vite** – Lightning-fast dev server and build tool
- **Axios** – API communication
- **React Router v6** – SPA routing

---

```
notes-app/
│
├── Backend/
│   ├── notes_api/
│   │   ├── __init__.py
│   │   ├── main.py             # 🚀 App entry point
│   │   ├── config.py           # App settings (SECRET_KEY, etc.)
│   │   ├── database.py         # SQLAlchemy DB engine + session logic
│   │   ├── models.py           # SQLAlchemy models (User, Note)
│   │   ├── schemas.py          # Pydantic schemas for validation
│   │   ├── auth_utils.py       # Password hashing + JWT handling
│   │   └── routers/
│   │       ├── __init__.py
│   │       ├── auth_routes.py  # /register, /login, /profile
│   │       └── notes.py        # CRUD for notes
│   ├── requirements.txt
│   └── (Optional folders: venv/, migrations/, logs/)
│
├── Frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Register.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Notes.jsx
│   │   ├── services/
│   │   │   └── api.js          # Axios-based API interactions
│   │   ├── App.js
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── (Optional: .env, dist/, node_modules/)
│
└── README.md
```



## 🔐 Features

- ✅ User Registration & Login
- ✅ JWT Authentication
- ✅ Protected Routes
- ✅ Create, Read, Update, Delete Notes
- ✅ Axios-based API integration
- ✅ Fully responsive UI

---


