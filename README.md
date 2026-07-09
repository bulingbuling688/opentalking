# OpenTalking Studio

OpenTalking Studio is a real-time digital-human workspace for building and operating avatar-based AI conversations. It combines avatar assets, persona configuration, knowledge and memory, speech providers, LLM providers, realtime playback, and private deployment into one production-oriented interface.

The project is designed for teams that need a controllable digital-human stack instead of a single-purpose demo. It can run in driverless mode for product validation, connect to OpenAI-compatible model services for conversation, and integrate local or remote avatar-driving backends when video synthesis is required.

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg" alt="Python">
  <img src="https://img.shields.io/badge/React-18-61dafb.svg" alt="React">
  <img src="https://img.shields.io/badge/FastAPI-009688.svg" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ed.svg" alt="Docker Compose">
</p>

## Live Deployment

- Public site: <https://opentalking.chatapi.fun>
- Web service: `5173`
- API service: `8000`
- Runtime mode: Docker Compose with `web`, `api`, `worker`, and `redis`

## What It Does

- Provides a studio-style workspace for selecting avatars, voices, persona, memory, knowledge, and model providers.
- Runs realtime digital-human conversation flows with LLM, speech, subtitle, and playback orchestration.
- Supports driverless mode for fast UI, API, and conversation validation without a video model.
- Supports OpenAI-compatible model configuration for LLM, speech recognition, text-to-speech, embedding, and related AI services.
- Organizes avatar assets, custom avatar upload, voice assets, scene assets, and role configuration in one product surface.
- Keeps API, worker, web frontend, and Redis separated so the system can be deployed and debugged service by service.
- Supports private VPS deployment behind Nginx, HTTPS, and a custom domain.

## Product Screens

The main workspace includes:

- left-side workflow and provider configuration
- center avatar asset library
- right-side selected-avatar preview and conversation controls
- side conversation panel for live session state

## Architecture

```text
Browser
  |
  | HTTPS
  v
Nginx
  |
  +-- Web UI: React + Vite + Tailwind CSS
  |
  +-- API: FastAPI + Uvicorn + Pydantic
        |
        +-- Redis
        +-- Worker runtime
        +-- LLM / STT / TTS / embedding providers
        +-- Avatar driver backends
```

## Tech Stack

- Frontend: React 18, Vite, TypeScript, Tailwind CSS, PostCSS
- API: Python, FastAPI, Uvicorn, Pydantic, Pydantic Settings
- Realtime: WebRTC, WebSockets, SSE-style event delivery
- Media: FFmpeg, OpenCV, Pillow, AV, MediaPipe-compatible processing paths
- AI providers: OpenAI-compatible APIs, speech providers, embedding providers, memory and retrieval integrations
- Runtime: Redis, API service, worker service, web service
- Deployment: Docker Compose, Nginx, HTTPS, Cloudflare DNS, VPS
- Operations: environment-based configuration, container logs, health checks, service-level restart commands

## Quick Start With Docker

Create the runtime config:

```bash
cp .env.example .env
```

Edit `.env` and configure the providers you want to use. Do not commit real API keys.

Start the stack:

```bash
docker compose -p opentalking up -d --build
```

Check the services:

```bash
docker compose -p opentalking ps
curl -I http://127.0.0.1:5173
curl http://127.0.0.1:8000/api/health
```

Open the Web UI:

```text
http://127.0.0.1:5173
```

## Local Development

Install frontend dependencies:

```bash
cd apps/web
npm install
npm run dev
```

Install backend dependencies in a Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip setuptools wheel
pip install -e .
```

Run the API service:

```bash
opentalking-api
```

Run the worker when the selected workflow requires background processing:

```bash
opentalking-worker
```

## Environment

Configuration is environment-variable driven. The deployment expects a server-side `.env` file for Docker Compose and a production-safe environment file for system service deployments.

Common configuration areas:

- LLM provider and API endpoint
- speech recognition provider
- text-to-speech provider
- embedding provider
- memory provider
- Redis URL
- avatar asset paths
- selected driver backend
- mock or driverless mode

Never commit secrets, API keys, cookies, private tokens, or production `.env` files.

## Deployment Notes

The production deployment used for the public site runs:

- `opentalking-web-1`
- `opentalking-api-1`
- `opentalking-worker-1`
- `opentalking-redis-1`

Useful commands:

```bash
docker compose -p opentalking ps
docker compose -p opentalking logs --tail=120 web
docker compose -p opentalking logs --tail=120 api
docker compose -p opentalking restart web
docker compose -p opentalking restart api worker
```

For public access, place Nginx in front of the web service and proxy API requests to the API service. Keep TLS, DNS, and provider keys outside the repository.

## Repository Layout

```text
apps/
  api/       FastAPI entrypoints
  web/       React/Vite frontend
configs/    runtime and model configuration examples
docker/     Dockerfiles for services
opentalking/
  runtime/   worker and orchestration runtime
  assets/    bundled runtime assets
```

## License

This repository is distributed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
