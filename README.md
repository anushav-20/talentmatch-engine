# TalentMatch — AI Resume Screening and Candidate-Job Matching Engine

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-09A3D5?logo=spacy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=white)

TalentMatch is a recruiter-facing tool that ranks many candidate resumes against one job description using NLP. It is built to be model-agnostic, so the similarity engine can be swapped (TF-IDF today, embeddings later) without touching the UI.

> **Stack:** Python · spaCy (NER) · scikit-learn (TF-IDF + cosine) · pdfplumber · python-docx · Flask · React · Vite

---

## Contents

- [Why I built this](#why-i-built-this)
- [Screenshots](#screenshots)
- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [API](#api)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Testing](#testing)
- [Security](#security)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Extending the project](#extending-the-project)
- [Future improvements](#future-improvements)
- [Further documentation](#further-documentation)

---

## Why I built this

The problem this project addresses, and the approach it takes:

- **Ranking, not a single score:** upload one job description and many resumes at once.
- **Explainable:** per-candidate keyword gaps show what is present and what is missing.
- **Swappable engine:** the matcher interface is separate from the UI.

## Screenshots

| Real candidate ranking for three sample resumes |
| --- |
| ![Real candidate ranking for three sample resumes](images/candidate_ranking.png) |

The chart is real output from the matching engine, ranking three sample resumes against a backend developer job description.

## Features

| Area | What it does |
| --- | --- |
| **Batch upload** | One job description (text or file) and multiple resumes, returned as a ranked list |
| **TF-IDF + cosine** | Scoring between the job description and each resume, with bigrams for phrase-level matching |
| **Keyword gaps** | Which job-description terms each candidate has and lacks |
| **NER** | spaCy named-entity recognition surfaces tools, products and organisations in each resume |
| **Model-agnostic** | `matcher.py` is the single place the similarity method lives |

## How it works

Every resume is scored against the same job description and the results are sorted.

```mermaid
flowchart LR
    JD([Job description]) --> M[matcher.py<br/>TF-IDF + cosine, bigrams]
    RS([Resumes x N]) --> P[parser.py<br/>PDF / DOCX / TXT]
    P --> M
    M --> G[Keyword gap per candidate]
    P --> NER[spaCy NER entities]
    M --> RK[Rank candidates]
    G --> OUT([Ranked shortlist])
    NER --> OUT
    RK --> OUT
```

1. `utils/parser.py` converts each uploaded resume to text.
2. `utils/matcher.py` builds TF-IDF vectors (with bigrams) and computes cosine similarity between the job description and each resume.
3. It reports which job-description terms are present or missing for each candidate.
4. spaCy NER extracts tools, products and organisations from each resume, and candidates are returned in ranked order.

## Quick start

Requires **Python 3** and **Node.js**.

### Backend

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm   # one-time: the spaCy model
python app.py
```

Server runs on `http://localhost:5000`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

App runs on `http://localhost:5173`.

## API

Base URL `http://localhost:5000`.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/match` | Multipart form with `job_description_text` or a `job_description` file, plus multiple `resumes` files. Returns the ranked candidate list |
| GET | `/api/health` | Health check |

## Scripts

| Command | Description |
| --- | --- |
| `python app.py` (in `backend/`) | Start the Flask API on port 5000 |
| `npm run dev` (in `frontend/`) | Start the Vite dev server with hot reload on port 5173 |
| `npm run build` (in `frontend/`) | Production build of the frontend into `frontend/dist/` |
| `npm run preview` (in `frontend/`) | Serve the production build locally |
| `python -m spacy download en_core_web_sm` | One-time download of the spaCy model |

## Project structure

```
talentmatch-engine/
├── backend/
│   ├── utils/
│   │   ├── matcher.py            # TF-IDF, cosine, keyword gaps, NER
│   │   └── parser.py             # PDF, DOCX and TXT to text
│   ├── app.py                    # Flask app and routes
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── App.jsx               # Upload form and ranked list
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## Architecture

- The similarity engine lives behind `utils/matcher.py`, so replacing TF-IDF with embeddings does not touch the routes or the UI.
- Parsing is separate from scoring.
- Uploads are limited to 15 MB.

More detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Testing

There are **no automated tests yet**. The project was checked by running it and exercising the endpoints by hand. `utils/matcher.py` is kept free of Flask code so it can be unit tested directly with pytest; adding that test suite is the first item under [Future improvements](#future-improvements).

## Security

This project is a portfolio demo. What the code does and does not do:

- There is **no authentication**: every endpoint is open to anyone who can reach the server. It is a local demo, not a hardened service.
- `app.run(debug=True)` is used, which exposes the Werkzeug debugger. Never run it that way on a reachable host; use a production WSGI server instead.
- CORS is enabled for all origins (`CORS(app)`).
- Uploads are capped at **15 MB** with `MAX_CONTENT_LENGTH`.
- Resumes contain personal data and there is no access control or retention policy. Automated ranking can also encode bias, so it should support a human reviewer, not replace one.

## Deployment

Not deployed anywhere. It runs locally with the Flask development server and the Vite dev server (see [Quick start](#quick-start)). For a real deployment I would serve the API with a production WSGI server (for example gunicorn) behind a reverse proxy, build the frontend with `npm run build`, set an explicit CORS allow-list, turn off debug mode and add authentication.

## Configuration

There are no environment variables. The spaCy model (`en_core_web_sm`), upload limit (15 MB) and port are set in the backend code.

## Extending the project

- **Embedding-based matching:** implement the same interface in `utils/matcher.py` with a sentence-embedding model.
- **Another file type:** add a branch in `utils/parser.py`.
- **Export:** add a CSV or PDF route in `app.py`.

## Future improvements

What I'd build next, roughly in priority order:

1. Unit tests with sample resumes as fixtures.
2. Swap TF-IDF for sentence-transformer embeddings.
3. Recruiter accounts and saved job-posting history.
4. Export the ranked shortlist as PDF or CSV.

## Further documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): modules, data flow and the reasoning behind the main pieces
- [`CONTRIBUTING.md`](CONTRIBUTING.md): workflow, conventions and the pull request checklist
- [`CHANGELOG.md`](CHANGELOG.md)

---

Built by Anusha V · https://www.linkedin.com/in/anushav20
