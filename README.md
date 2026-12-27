# Rhys Analytics · Deployment Lab

Based on the [Vercel Next.js + FastAPI starter](https://github.com/vercel/examples/tree/main/services/nextjs-fastapi) under the [MIT license](license.md). The initial release demonstrates frontend and backend requests with sample data.

## Verification

Click **Call /svc/api/status** twice. Each successful response should include a fresh UTC timestamp from `get_status()` in `backend/main.py`. Test changes on a preview branch before merging into production.

## Next.js + FastAPI Services

Minimal example showing Vercel Services with:

- `frontend` (Next.js) mounted at `/`
- `backend` (FastAPI) mounted at `/svc/api`

It demonstrates:

1. A **Next.js API route** at `/api/hello`
2. A **FastAPI backend route** at `/svc/api/status`
3. Public routes via **rewrites** in `vercel.json`

## Project structure

```txt
nextjs-fastapi/
├── backend/
│   ├── main.py
│   └── pyproject.toml
├── frontend/
│   ├── app/
│   │   ├── api/hello/route.js
│   │   ├── globals.css
│   │   ├── layout.js
│   │   └── page.js
│   ├── next.config.js
│   └── package.json
└── vercel.json
```

## Services config

Configuration in `vercel.json`:

- routes `/(.*)` to `frontend`
- routes `/svc/api` to `backend`

## Run locally

```bash
vercel dev
```

Open `http://localhost:3000` and try:

- `/api/hello` (Next.js API route)
- `/svc/api/status` (FastAPI backend route)
