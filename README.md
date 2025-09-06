
# VINSource — Zero‑Config (works on first deploy)

- **No setup required**: If `OPENAI_API_KEY` is missing, the app runs in **Demo mode** and still returns structured results (template-based from VIN decode).
- Add `OPENAI_API_KEY` later to enable **AI mode** (Vision + JSON Schema).

## Deploy (No CLI)
1. Push this folder to a new GitHub repo.
2. Vercel → New Project → Import → Deploy. That's it (demo works).
3. Optional: add `OPENAI_API_KEY` and redeploy to switch to AI mode.

## Endpoints
- `POST /api/build-listing` → returns `{ data, mode: "demo"|"ai" }`
- `GET /api/status` → `{ mode }`
- `GET /api/decode?vin=...` → NHTSA passthrough

## Local
npm i && npm run dev
