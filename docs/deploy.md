How the live demo is deployed on Render (moved here from the README).

## Deploy

- **Backend** (Render Web Service): Root Directory `backend`, Build
  `pip install -r requirements.txt`, Start
  `uvicorn main:app --host 0.0.0.0 --port $PORT`. Environment variables:
  `OPENAI_API_KEY` and `CORS_ORIGINS` (the frontend address, no trailing
  slash).
- **Frontend** (Render Static Site): Root Directory `frontend`, Build
  `npm install && npm run build`, Publish `dist`. Environment variable:
  `VITE_API_URL` (the backend address, no trailing slash). It is read at
  build time, so redeploy after changing it.
- The SQLite database (`DATABASE_PATH`) and `backend/uploads/` need
  persistent storage if the data must survive a restart.
