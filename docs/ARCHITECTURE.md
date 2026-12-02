# Architecture

This document explains how TalentMatch is put together. The [README](../README.md) gives the overview.

## 1. Goals

- Rank many candidates at once.
- Explain each ranking with keyword gaps.
- Keep the scoring method replaceable.

## 2. Modules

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

## 3. Flow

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

## 4. Design notes

- Bigrams let phrases like "machine learning" match as phrases, not just words.
- Keeping the matcher interface narrow is what makes a later embedding swap cheap.

## 5. Known limitations

- Lexical matching misses synonyms.
- No evaluation against human-ranked data.
- English only.
