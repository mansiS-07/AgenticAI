# AI Research Assistant

A full-stack research assistant built with FastAPI and React. Submit a topic and watch a three-step agent pipeline (Researcher, Analyst, and Writer) run in real time over Server-Sent Events (SSE). The final report is rendered as Markdown.

The app runs in demo mode without an API key. Set an OpenRouter key to generate responses with a live model.

## Features

- Real-time agent status updates over SSE
- Markdown research report output
- Demo mode that works without external API credentials
- Optional OpenRouter integration
- Configurable backend URL and CORS origins

## Project layout

```text
backend/
  main.py              FastAPI app and agent pipeline
  requirements.txt     Python dependencies
  .env.example         Backend environment template
frontend/
  src/                 React application and components
  package.json         Frontend scripts and dependencies
  vite.config.js       Vite configuration
```

## Run locally

Requirements: Python 3.10+ and Node.js 20.19+ or 22.12+.

### Backend

```bash
cd backend
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optionally copy `.env.example` to `.env` in the `backend` directory and add your OpenRouter key. Without it, the app uses demo responses.

```bash
uvicorn main:app --reload --port 8000
```

The backend health endpoint is available at `http://localhost:8000/health`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. By default, the frontend connects to `http://localhost:8000`. To use a different backend URL, set `VITE_API_URL` in `frontend/.env.local` (for example, `VITE_API_URL=https://your-api.example.com`).

## Environment variables

| Variable | Used by | Purpose | Default |
| --- | --- | --- | --- |
| `OPENROUTER_API_KEY` | Backend | Enables live model responses | Demo mode when unset |
| `ALLOWED_ORIGINS` | Backend | Comma-separated allowed browser origins | Local Vite origins |
| `VITE_API_URL` | Frontend | Backend base URL, without a trailing slash | `http://localhost:8000` |

Keep real credentials in local environment files or deployment settings. Do not commit them.

## Deploy to Render

The root `render.yaml` defines a Python API service and a static frontend service. In Render, create a Blueprint from this GitHub repository and deploy both services. The blueprint sets the API health check to `/health`, serves the built frontend from `frontend/dist`, and configures `VITE_API_URL`, `ALLOWED_ORIGINS`, and `APP_ORIGIN` for the default Render service names.

If you rename either service or use a custom domain, update the corresponding URLs in the Render environment: `VITE_API_URL` must be the API base URL without a trailing slash, while `ALLOWED_ORIGINS` must contain the exact frontend origin (scheme and hostname, comma-separated if there is more than one). `APP_ORIGIN` should be the frontend origin. These are public URLs, not secrets.

Set `OPENROUTER_API_KEY` in the backend service's Render environment only if live model responses are needed. Keep it out of GitHub and out of all `VITE_*` variables. Without it, the backend continues to use demo responses. Never commit a real `.env` file; the checked-in `.env.example` files contain placeholders only.

The backend stores active SSE job queues in process memory. Keep one backend instance for this version; multiple instances or restarts can lose active jobs. A shared store such as Redis and a durable job design would be needed before scaling across instances.

## Environment variables

| Variable | Service | Purpose |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | Backend | Optional key for live model responses |
| `ALLOWED_ORIGINS` | Backend | Comma-separated frontend origins allowed by CORS |
| `APP_ORIGIN` | Backend | Frontend URL sent as OpenRouter attribution |
| `VITE_API_URL` | Frontend build | Backend base URL, without a trailing slash |
