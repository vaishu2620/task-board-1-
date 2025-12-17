# Task Board Application

## Overview
A full-stack task management application built with Python (FastAPI) backend and React frontend with Tailwind CSS styling.

## Project Architecture

### Backend (Python/FastAPI)
- **Location**: `backend/main.py`
- **Port**: 8000
- **Framework**: FastAPI with uvicorn
- **Storage**: In-memory (runtime only)

### Frontend (React/Vite)
- **Location**: `src/`
- **Port**: 5000 (proxies API to backend)
- **Framework**: React 19 + Vite 7
- **Styling**: Tailwind CSS v4

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | List all tasks |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/{id}` | Update task (toggle complete, change priority) |
| DELETE | `/api/tasks/{id}` | Delete a task |
| GET | `/api/stats` | Get task statistics |
| GET | `/api/quote` | Get a random motivational quote |

## Unique Features

1. **Priority Levels**: Tasks can be assigned High/Medium/Low priority with color coding
2. **Motivational Quotes**: Celebratory messages appear when completing tasks
3. **Smart Filtering**: Filter by status (All/Active/Completed) or priority (High/Medium/Low)
4. **Progress Bar**: Visual indicator of task completion percentage

## Running the Application

The application uses two workflows:
- **Backend API**: `cd backend && python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload`
- **Frontend**: `npm run dev`

## Key Files

- `backend/main.py` - FastAPI server with all endpoints
- `src/App.jsx` - Main React component with all UI logic
- `src/index.css` - Tailwind CSS imports
- `vite.config.js` - Vite configuration with API proxy
