# TaskApp Frontend

A responsive task-management dashboard with real-time chat and an AI task
assistant. Built with React, TypeScript, and Vite; it connects to the TaskApp
backend for authentication, tasks, conversations, and agent requests.

## Features

- Create, edit, complete, filter, and delete tasks.
- Chat with the TaskBot and exchange messages in real time.
- Ask the task assistant to view or manage tasks, with its actions visible in
  the conversation.
- Sign in with the TaskApp backend and keep the session across page refreshes.
- Send frontend errors to Sentry when a DSN is configured.

## Tech stack

React 19 · TypeScript · Vite · Tailwind CSS · Axios · Socket.IO Client · Sentry

## Getting started

### Requirements

- Node.js 20 or newer and npm.
- A running TaskApp backend.

### Install and run

```sh
git clone https://github.com/ArnauJimenez/task-app-frontend.git
cd task-app-frontend
npm ci
cp .env.example .env.local
npm run dev
```

Vite starts the app at `http://localhost:5173`.

### Environment variables

Set these values in `.env.local` for local development and in the deployment
platform for production:

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | Backend base URL. The app adds `/api` unless the URL already ends with it. |
| `VITE_SOCKET_URL` | Socket.IO server URL. Optional when it shares the API origin. |
| `VITE_SENTRY_DSN` | Optional Sentry DSN for frontend error reporting. |
| `VITE_SENTRY_TEST_BUTTON` | Set to `true` only when you need the Sentry test button outside development. |

The example file uses `http://localhost:3000` for the API and Socket.IO. If the
frontend and backend use different origins, configure the backend to allow the
frontend's origin in its CORS settings.

> **Security:** Vite embeds `VITE_*` values in the browser bundle. Do not put
> private credentials, API keys, or server-side secrets in these variables.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server. |
| `npm run build` | Type-check and create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint. |
| `npm test` | Run the configured login form unit tests. |
| `npx vitest run src` | Run the frontend component and service unit tests. |
| `npx playwright test` | Run browser end-to-end tests; a backend must be available. |

## Deploy with Vercel

1. Import `ArnauJimenez/task-app-frontend` into Vercel.
2. Select **Vite** as the framework preset and keep the root directory at `.`.
3. Use `npm run build` as the build command and `dist` as the output directory.
4. Add `VITE_API_URL` and `VITE_SOCKET_URL` for the target environment.
5. Make sure the backend allows the deployed frontend origin through CORS.

Vite variables are applied at build time. Redeploy after changing them.

## Docker

The included Dockerfile builds the app and serves the static files with Nginx:

```sh
docker build -t task-app-frontend .
docker run --rm -p 8080:80 task-app-frontend
```

Open `http://localhost:8080`. The current Dockerfile does not expose build
arguments for `VITE_*`, so the image uses the values available during its build.
Setting them with `docker run -e` will not change an image that has already
been built. For a production backend URL, use Vercel or extend the Docker build
to pass the frontend variables into the build stage.

---

Built by [Arnau Jimenez](https://github.com/ArnauJimenez).
