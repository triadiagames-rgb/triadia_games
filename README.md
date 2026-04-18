# Triadia Games Federation

This repository is split into two separate apps:

- `frontend/` - Vite + React web app
- `backend/` - Express API server

## Setup

1. Install frontend dependencies:
   `cd frontend && npm install`
2. Install backend dependencies:
   `cd ../backend && npm install`

## Run

Open two terminals from the repository root:

1. Frontend (port 3000):
   `npm run dev:frontend`
2. Backend (port 5000):
   `npm run dev:backend`

Health check endpoint:

`GET http://localhost:5000/api/health`