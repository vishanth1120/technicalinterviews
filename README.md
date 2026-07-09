# Interview Bay — AI Technical Interview Platform

A working prototype of an AI-run technical interview platform: resume upload,
personalized question generation, a live coding round with real test
execution, webcam-based video analysis, and a recruiter dashboard.

Code is fully separated:
- `backend/` — Python (Flask) REST API (shared by both frontends below)
- `frontend/` — plain HTML/CSS/JS, dark "IDE / live broadcast" theme
- `frontend-alt/` — same pages, same API calls, alternate light
  "graded exam paper" theme (signature element: a red grading stamp
  around scores). Pick whichever look you prefer — both talk to the
  same backend and same `api.js` logic.

## 1. Run the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The API starts at `http://localhost:5000`. A SQLite file
(`interview_platform.db`) is created automatically on first run.

## 2. Run the frontend

No build tooling needed — it's static HTML. Easiest option:

```bash
cd frontend         # or: cd frontend-alt
python -m http.server 8000
```

Then open `http://localhost:8000/index.html`.

(Opening the HTML files directly via `file://` also mostly works, except
webcam access in `interview.html`, which browsers require to be served over
`http://localhost` or `https://`.)

If your backend runs somewhere other than `localhost:5000`, update
`API_BASE` at the top of `frontend/api.js`.

## Flow

1. **`index.html`** — candidate registers (name/email/role) → `POST /api/candidates`
2. **`upload.html`** — resume upload → `POST /api/upload-resume` parses the
   PDF/DOCX/TXT and extracts a skills list + rough years of experience
3. **`interview.html`**
   - `GET /api/questions/:id` generates a personalized set of concept +
     coding questions from the detected skills
   - Concept answers → `POST /api/submit-answer` (graded with a keyword
     coverage rubric)
   - Coding answers → `POST /api/submit-code` (executed in a sandboxed
     subprocess against hidden test cases, with a timeout)
   - Video response → `POST /api/analyze-video` (OpenCV face/eye detection
     over sampled frames → presence / engagement / stability scores)
4. **`dashboard.html`** — `GET /api/dashboard` lists every candidate ranked
   by a weighted overall score (50% coding, 25% concept answers, 25% video
   signals), with a per-candidate detail drawer via `GET /api/candidate/:id`

## Where to plug in real AI

This prototype uses cheap, dependency-light heuristics so it runs with zero
API cost. Each of these is written as an isolated function so you can swap
in a real model without touching the rest of the app:

- `backend/question_bank.py` → `generate_questions()` — replace the
  template bank with a call to the Anthropic Messages API using the
  candidate's resume text as context
- `backend/question_bank.py` → `grade_concept_answer()` — replace the
  keyword rubric with an LLM grader/rubric call
- `backend/video_analysis.py` → `analyze_video()` — swap the OpenCV
  cascades for a hosted gaze/emotion/video-AI model

## Notes on the code sandbox

`backend/code_runner.py` executes candidate code in a separate Python
subprocess with a 5-second timeout, so a broken or infinite-looping
submission can't hang the API. For a real production deployment, run
submissions in a properly locked-down container (gVisor/Firecracker) or a
managed code-execution API instead of a bare subprocess.
