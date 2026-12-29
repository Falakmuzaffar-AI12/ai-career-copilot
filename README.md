# AI Career Copilot

An AI-powered resume analysis and career guidance web application built for the **Apno AI** internship task. It evaluates a candidate's resume against a target job description using Google Gemini, returning a structured ATS compatibility score (0–100), executive summary, strengths, missing keywords, and grounded improvement suggestions without inventing qualifications.

## Live Demo
- **App:** https://ai-career-copilot-rust.vercel.app
- **Repository:** https://github.com/Falakmuzaffar-AI12/ai-career-copilot

## Features

- **ATS Compatibility Scoring (0–100):** Evaluates resume-to-job-description alignment and returns validated JSON output.
- **Strengths & Keyword Gap Analysis:** Highlights relevant qualifications already present and surfaces missing terms from the job description.
- **Grounded Career Recommendations:** Enforces strict instructions not to fabricate experience, projects, or skills.
- **Resilient Gemini Inference (`api/analyze.js`):** Implements retry logic with backoff and multi-model fallback across transient `503` (high demand) and `429` (rate limit) responses, plus `404` model-skipping.
- **Serverless-Ready Architecture:** Designed to run locally via `vercel dev` (`http://localhost:3000/`) and deploy as a Vercel serverless function.

## Screenshots

The repository includes UI and analysis captures under `screenshots/`:

| Preview | File | Description |
| --- | --- | --- |
| ![Analysis 1](screenshots/Analysis1.jpg) | `screenshots/Analysis1.jpg` | AI Career Copilot interface & initial analysis view |
| ![Analysis 2](screenshots/Analysis2.jpg) | `screenshots/Analysis2.jpg` | Resume and job description evaluation output |
| ![Analysis 3](screenshots/Analysis3.jpg) | `screenshots/Analysis3.jpg` | Strengths and missing keywords breakdown |
| ![Analysis 4](screenshots/Analysis4.jpg) | `screenshots/Analysis4.jpg` | Actionable resume improvement suggestions |
| ![Analysis 5](screenshots/Analysis5.jpg) | `screenshots/Analysis5.jpg` | Analysis Results view (ATS score card & summary) |

> Note: Make sure the filenames inside `screenshots/` match exact case on Linux/Vercel builds (`Analysis1.jpg`–`Analysis5.jpg`).

## Project Structure

```text
ai-career-copilot/
├── api/
│   └── analyze.js          # Serverless POST endpoint + Gemini fallback/retry handler
├── screenshots/
│   ├── Analysis1.jpg
│   ├── Analysis2.jpg
│   ├── Analysis3.jpg
│   ├── Analysis4.jpg
│   └── Analysis5.jpg
├── .gitignore              # Excludes node_modules, .vercel, .env, and .env.local
├── index.html              # Frontend UI for resume & JD input and results display
├── package.json
├── package-lock.json
└── README.md
```

> **Security Note:** `.env`, `.env.local`, `node_modules/`, and `.vercel/` are intentionally excluded from version control via `.gitignore` so API keys and local build artifacts are never exposed publicly.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (`index.html`)
- **Backend / API:** Node.js serverless function (`api/analyze.js`)
- **AI SDK:** `@google/generative-ai` (Google Gemini API)
- **Hosting / Local Dev:** Vercel (`vercel dev` / Vercel deployments)

## Setup & Local Development

1. **Clone the repository**
   ```bash
   git clone [https://github.com/Falakmuzaffar-AI12/ai-career-copilot.git](https://github.com/Falakmuzaffar-AI12/ai-career-copilot.git)
   cd ai-career-copilot
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file in the project root (do **not** commit it to Git; for production, add `GEMINI_API_KEY` in your Vercel Project Settings):
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Run locally with Vercel CLI**
   ```bash
   npx vercel dev
   ```
   Open `http://localhost:3000/` in your browser.

## API Reference

### `POST /api/analyze`

**Request Body**
```json
{
  "resume": "Candidate resume text...",
  "jobDesc": "Target job description text..."
}
```

**Success Response (`200 OK`)**
```json
{
  "ats_score": 75,
  "summary": "A short evaluation of the resume.",
  "strengths": ["Relevant strength 1", "Relevant strength 2"],
  "missing_keywords": ["Missing keyword 1", "Missing keyword 2"],
  "improvements": ["Specific improvement 1", "Specific improvement 2"]
}
```

**Error Responses**
- `400` — Missing or non-string `resume` / `jobDesc`.
- `405` — Method other than `POST`.
- `500` — Missing `GEMINI_API_KEY` or invalid/unexpected response format.
- `503` — Upstream Gemini models are busy/rate-limited after retries.

## Reliability & Model Fallback

High-traffic Gemini endpoints can occasionally return `503` or `429`. `api/analyze.js` mitigates this by:
- Iterating through an ordered list of Gemini Flash models with short backoff retries.
- Requesting structured JSON (`responseMimeType: "application/json"`) at low temperature (`0.3`).
- Validating `ats_score` bounds (`0`–`100`) and array/string fields before returning `200`.

## Internship Context

Built as the final task for the **Apno AI** internship program.
Built by **Falak Muzaffar**
