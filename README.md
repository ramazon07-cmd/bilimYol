# BilimYol

**A school assessment and study-planning platform built with Django REST and React.**

BilimYol turns an entrance practice test into a study plan. Students can see which skills need work, teachers can review class results, and parents can follow progress without relying on a single overall score.

[Open the web app](https://bilim-yol.vercel.app/) · [Deployment guide](deploy/CONTABO.md)

## What it does

| Role | Workflow |
| --- | --- |
| Student | Take grade-specific assessments, review subject and skill breakdowns, and follow a personal study plan. |
| Teacher | Review class results, assign work, and approve study plans. |
| Parent | Follow a child's results, weekly tasks, and university goals. |
| Administrator | Assign exams to a class or individual and run a short Math, English, and IQ intake assessment. |

The app scores subjects separately on a 100-point scale. University goal tracking uses admin-verified IELTS and SAT scores rather than unverified entries. The intake assessment is a separate workflow and does not display university goals.

## Stack and structure

- [`backend/`](backend/) uses Django 5.2, Django REST Framework, and SimpleJWT. Local development uses SQLite; production can use PostgreSQL.
- [`frontend/`](frontend/) uses React, TypeScript, and Vinext. The frontend includes role-based dashboards, charts, and printable reports.
- [`deploy/`](deploy/) contains deployment instructions.

## Run locally

Clone the repository, then start the API from the repository root:

```bash
git clone https://github.com/ramazon07-cmd/bilimYol.git
cd bilimYol/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

Start the frontend in a second terminal from the repository root:

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

Open the URL printed by the frontend dev server. The API serves [Swagger docs](http://localhost:8000/api/docs/) locally. Use the local seed command only with `DEBUG=True` and synthetic data. For the grades 2–4 math question bank, run `python manage.py seed_math_diagnostics` in the backend.

## Development checks

Run `python manage.py test` in `backend/`. Run `npm run lint`, `npm run lint:theme`, and `npm run build` in `frontend/`.

For production, use a separate PostgreSQL database, a unique secret key, and `DEBUG=False`. Keep frontend demo mode off and do not seed demo accounts into production.
