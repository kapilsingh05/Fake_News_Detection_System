# News Verifier deployment layout

This copy separates the web client from the services it calls:

```text
frontend/          React + Vite app (deploy this folder to Vercel)
backend/node/      Gemini verification API (Render web service)
backend/fastapi/   related-source search API (Render web service)
render.yaml        Render Blueprint for both backend services
```

The backend has two services because the Node API calls the Python FastAPI source-search API. They both belong under `backend/`, but Render must run them as separate web services.

## Run locally in VS Code

Open this folder in VS Code and use three terminals.

1. Frontend terminal:

   ```sh
   cd frontend
   npm install
   cp .env.example .env
   npm run dev
   ```

   On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

2. Node API terminal:

   ```sh
   cd backend/node
   npm install
   cp .env.example .env
   ```

   Put your Gemini key in `backend/node/.env`, then run:

   ```sh
   npm start
   ```

3. FastAPI terminal (Windows PowerShell):

   ```powershell
   cd backend/fastapi
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python -m uvicorn api.main:app --host 0.0.0.0 --port 10000
   ```

   The local API addresses are `http://localhost:5173`, `http://localhost:3000/health`, and `http://localhost:10000/health`.

## Deploy the frontend to Vercel

Import the repository in Vercel and set **Root Directory** to `frontend`. Vercel will use `npm run build` and the `dist` output directory.

Add this environment variable in the Vercel project settings, replacing the example with the deployed Node service URL:

```text
VITE_GEMINIAPIURL=https://news-verification-api.onrender.com/verify-news
```

Redeploy after changing Vercel environment variables.

## Deploy the backend to Render

Create a Render Blueprint from the repository root and select `render.yaml`. It defines two Render web services:

- `news-verification-api` (Node): runs Gemini verification.
- `news-verification-sources` (Python): searches for related sources.

Set `GEMINI_API_KEY` in the Node service's Render environment settings. The Blueprint's `NEWSAPIURL` points the Node service at the Python service. If Render assigns a different service hostname, update `NEWSAPIURL` to `https://<your-fastapi-service>.onrender.com/api/analyze`.

After Vercel provides the final frontend domain, replace `https://your-frontend.vercel.app` in `FRONTEND_ORIGINS` on both Render services with that domain. Multiple allowed domains can be comma-separated.

Do not commit `.env` files or put `GEMINI_API_KEY` in the frontend or Vercel settings. Only the Node service needs the Gemini key.

## Note about the browser extension

The extension source is kept at `frontend/extension`. Its popup currently calls `http://localhost:3000/verify-news`; change that URL and the extension's host permission to the deployed Node service URL if you also want to publish/use the extension against Render.
