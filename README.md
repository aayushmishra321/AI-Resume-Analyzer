# AI Resume Analyzer

Full-stack app that scores a resume for ATS (Applicant Tracking System) fit using the Google Gemini API, and generates cover letters.

## What it does

- Upload a resume as PDF or DOCX. Text is extracted with pdf-parse and mammoth; the file is stored in Cloudinary.
- Gemini is prompted to return JSON with overall, content, keyword, format and ATS scores (0-100), matched and missing keywords against an optional job description, missing skills, suggestions, strengths and improvements. The server pulls the JSON out of the reply and parses it.
- If the Gemini call or the JSON parsing fails, the API returns a keyword-based fallback analysis instead of an error. Cover letters fall back to a template the same way.
- Cover letter generation and PDF reports (PDFKit).
- Per-user analysis history and dashboard stats.

## Tech stack

- Frontend: React, TypeScript, Vite, MUI, Radix UI, Zustand, Axios
- Backend: Node.js, Express, MongoDB (Mongoose)
- Auth: JWT access token (default expiry 7d), passwords hashed with bcryptjs
- Hardening: Helmet, express-mongo-sanitize, express-validator, express-rate-limit
- Other: Multer (memory storage), Winston logging, Cloudinary

## Rate limits

- All `/api/` routes: 100 requests per 15 min per IP.
- Login: 5 attempts per 15 min per IP.
- `rateLimiter.js` also defines limiters for analysis (10/hour), cover letters (15/hour) and uploads (20/hour), but they are not attached to any route yet.

## Structure

- `frontend/` - React + Vite app (pages, components, Zustand store, API service)
- `backend/` - Express API
  - `routes/` auth, users, resumes, analysis, cover letters
  - `models/` User, Resume, CoverLetter
  - `middleware/` auth, rate limiting, validation, error handling
  - `utils/` Gemini analyzer, PDF/DOCX parser, PDF generator, logger
- `start-backend.bat`, `start-frontend.bat` - Windows start scripts

## Run locally

1. Start MongoDB.
2. Backend:
   ```
   cd backend
   npm install
   npm run dev      # nodemon, or: npm start
   ```
3. Frontend:
   ```
   cd frontend
   npm install
   npm run dev
   ```

The backend reads `backend/.env`. There is no `.env.example` yet.

| Variable | Notes |
| --- | --- |
| `MONGODB_URI` | defaults to `mongodb://localhost:27017/resume-analyzer` |
| `JWT_ACCESS_SECRET` | required |
| `JWT_ACCESS_EXPIRES_IN` | default `7d` |
| `GEMINI_API_KEY` | required for AI analysis |
| `GEMINI_MODEL` | model name used in the Gemini request URL, no default |
| `GEMINI_MAX_TOKENS` | default 8192 |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | file storage |
| `PORT` | default 5001 |
| `FRONTEND_URL` | allowed CORS origin(s), comma separated |
| `MAX_FILE_SIZE`, `LOG_LEVEL`, `BACKEND_URL` | optional |

Frontend defaults to `http://localhost:5001/api`; override with `VITE_API_URL` and `VITE_API_BASE_URL`.
