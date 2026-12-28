<div align="center">

# Crime Copilot Console

**Ask questions about police FIR data in plain English, and see the answers next to a live map and case network.**

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />

[Live demo](https://divyadristi.vercel.app) · [How it works](#how-it-works) · [API](#api) · [Getting started](#getting-started)

<a href="https://divyadristi.vercel.app"><img src="./docs/preview.jpg" width="90%" alt="Crime Copilot console showing cases on a map of Bengaluru" /></a>

</div>

---

## About

Crime Copilot is a hackathon project for the Karnataka State Police conversational AI challenge. It gives investigators one console for searching FIRs, viewing cases on a map and tracing links between them.

> The CSV files in this repository are synthetic, created for the demo by `generate_data.py`.

## Features

- **Natural-language search.** Questions are turned into database queries by a language model.
- **Explainable answers.** Each answer comes back with the query that produced it.
- **Read-only by design.** The chat pipeline accepts only `SELECT` statements and rejects destructive keywords.
- **Case map.** Incidents plotted with Leaflet.
- **Network view.** Connections around a selected case.
- **Audit trail, CSV upload and PDF export** of the chat history.

## How it works

```mermaid
flowchart LR
    A[Investigator] --> B[React console]
    B --> C[FastAPI on Catalyst AppSail]
    C --> D[LLM: question to query]
    D --> E[SELECT-only check]
    E --> F[(Catalyst Data Store)]
    F --> C
    C --> B
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/chat` | Ask a question |
| `GET` | `/api/dashboard` | Overview figures |
| `GET` | `/api/cases`, `/api/case/{caseId}` | List cases, view one |
| `GET` | `/api/hotspots` | Hotspot data |
| `GET` | `/api/network/{caseId}` | Case connections |
| `GET` | `/api/analytics`, `/api/audit` | Analytics, audit log |

Interactive docs are at `/docs` while the backend is running.

## Getting started

**Frontend**

```bash
git clone https://github.com/Aarush47/crime-copilot-console.git
cd crime-copilot-console/frontend
npm install
npm run dev
```

In development, `/api` requests are proxied to the hosted backend. Change the target in `vite.config.ts` to use a local one.

**Backend** (Python 3.12)

```bash
cd backend/appsail
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py     # http://localhost:9000
```

Use `backend/.env.example` as the template for your settings. Live data needs a Zoho Catalyst project.

## Roadmap

- Kannada and voice input
- Server-side PDF reports

---

<div align="center">

Built by [Aarush Yadav](https://github.com/Aarush47) · [Portfolio](https://aaarushyadav.me)

</div>
