# AI Resume Analyzer

Full-stack web app that analyzes a resume against ATS (Applicant Tracking System) criteria using Google Gemini AI, and generates cover letters.

## What it does

- Upload a resume as PDF or DOCX (parsed with pdf-parse and mammoth); files are stored in Cloudinary.
- Gemini returns the analysis as structured JSON: overall, content, keyword, format and ATS scores (0-100), matched and missing keywords against an optional job description, missing skills, suggestions, strengths and improvements.
- If the Gemini call fails, the API returns a keyword-based fallback analysis instead of an error.
- Generates cover letters and downloadable PDF reports (PDFKit).
- Per-user analysis history and dashboard stats.

## Tech stack

- **Frontend:** React, TypeScript, Vite, MUI + Radix UI, Zustand, Axios
- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT auth (bcryptjs)
- **Security:** per-route rate limiting (express-rate-limit), Helmet, express-mongo-sanitize, express-validator
- **Other:** Multer uploads, Winston logging, Cloudinary, Google Gemini API

## Project structure

- `frontend/` - React + Vite app (pages, components, Zustand store, API services)
- `backend/` - Express API: routes for auth, users, resumes, analysis and cover letters, with models, middleware (auth, rate limiting, validation, error handling) and utils (AI analyzer, PDF parser/generator, logger)
- `start-backend.bat` / `start-frontend.bat` - Windows start scripts

## Running locally

1. Start MongoDB.
2. Backend: `cd backend && npm install`, create a `.env` (see `process.env` usage: `MONGODB_URI`, `JWT_ACCESS_SECRET`, `GEMINI_API_KEY`, `CLOUDINARY_*`, `PORT`, `FRONTEND_URL`), then `npm run dev` (nodemon) or `npm start`.
3. Frontend: `cd frontend && npm install && npm run dev`.
