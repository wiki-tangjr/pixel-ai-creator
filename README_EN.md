# AI Creator Platform

A multimodal content-creation application that brings AI-assisted writing, image and video generation, and presentation workflows together. The repository includes a FastAPI backend, a Vue frontend, and Docker Compose deployment configurations.

> This repository extends and adapts an open-source AI creator project. See the included `LICENSE` and relevant source-file notices for upstream license and attribution requirements.

## Features

- **AI writing** for articles, social posts, business documents, papers, and marketing copy.
- **Image creation** with text-to-image generation, variations, and AI editing.
- **Video creation** from text or images, with AI voice-over workflows.
- **Presentation creation** with topic and outline generation and online editing.
- **Multiple model providers**, including OpenAI, Claude, Qwen, Ernie Bot, and Zhipu AI.
- **Publishing workflows** for supported content platforms.
- **Accounts and usage management** with credits and membership features.

## Technology

| Layer | Technologies |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy, MySQL, Redis, JWT |
| Frontend | Vue 3, TypeScript, Vite, Element Plus, Pinia |
| Deployment | Docker Compose |

## Repository layout

```text
.
├── backend/       # FastAPI service, API, models, and business logic
├── frontend/      # Vue application
├── docs/          # Feature, API, deployment, and database documentation
├── assert/        # Project assets
├── docker-compose.yml
└── docker-compose.full.yml
```

## Local development

### Prerequisites

- Python 3.13+
- Node.js 22+
- MySQL 8.0+
- Redis 6.0+

### Clone the repository

```bash
git clone https://github.com/wiki-tangjr/pixel-ai-creator.git
cd pixel-ai-creator
```

### Start the backend

```bash
cd backend
pip install -r requirements.txt
cp ../.env.example ../.env
python -m uvicorn app.main:app --reload
```

### Start the frontend

Run in a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend is available at `http://localhost:5173`; the API documentation is at `http://localhost:8000/docs`.

## Docker deployment

For an existing MySQL and Redis instance:

```bash
cp .env.example .env
# Set database, Redis, JWT, and model-provider configuration
docker compose up -d --build
```

To start MySQL and Redis locally with the application:

```bash
cp .env.example .env
docker compose -f docker-compose.full.yml up -d --build
```

See [Baota deployment guide](DEPLOY_BAOTA.md) and the documentation in `docs/` for additional details.

## Configuration

Copy `.env.example` to `.env` and configure database, Redis, JWT, and model-provider settings. `deploy.env.example` contains deployment-related examples. Use your own credentials and keep real secrets out of the repository.

## Development notes

The repository includes project conventions in `.clinerules`, implementation tracking in `TRACKING_IMPLEMENTATION.md`, and a work summary in `WORK_SUMMARY.md`.

## Documentation

- [Features](docs/FEATURES.md)
- [API reference](docs/API_REFERENCE.md)
- [Deployment guide](docs/DEPLOYMENT.md)
- [Database design](docs/DATABASE.md)

## License

See [LICENSE](LICENSE). Review the license requirements for upstream code and bundled assets before using, modifying, or redistributing them.
