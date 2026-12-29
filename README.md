# CodeAssistX

**Live demo:** https://code-assist-x-frontend.vercel.app/

A web-based code analysis tool that explains how Python code works.
It helps users understand the internal structure of their code and
generates an AI explanation in natural language.

## Features

When you write Python code and click **Run**, the frontend sends it to
the backend, which:

- generates the AST (abstract syntax tree)
- creates a flowchart using Mermaid
- produces a trace log
- generates an explanation of the code using OpenAI

## Tech

- **Frontend:** React, Vite, Monaco Editor (deployed on Vercel)
- **Backend:** Python, FastAPI, OpenAI API (deployed on Render)

> The backend runs on a free plan and sleeps when it is not used.
> The first request can take a minute or two.

## Run locally

Backend:

```sh
cd backend
export OPENAI_API_KEY=your_key   # required, the backend does not start without it
bash run_backend.sh
```

Frontend, in a second terminal:

```sh
cd frontend
npm install
npm run dev
```

The frontend calls the deployed backend by default. To use your local
one, change the URL in `frontend/src/App.jsx` to
`http://localhost:8000/analyze`.

## Security note

The backend executes the submitted Python code without a sandbox.
Run it only on your own machine, with code you trust.
