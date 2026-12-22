# AI Job Search Assistant

Backend and deployment prototype for an AI-assisted job-search platform.

## Implemented in This Repository

- FastAPI application entry point and API routers
- Authentication, user, resume, job, application, agent, chat, and health routes
- SQLAlchemy/PostgreSQL session setup
- LangChain/OpenAI integration hooks
- Resume analysis and ATS-style match-scoring agent code
- Mock job-search results when no live provider is configured
- Docker and Docker Compose configuration
- Google Cloud deployment scripts
- Backend tests
- OpenTelemetry and structured logging setup

## Visible Stack

- Python and FastAPI
- SQLAlchemy and PostgreSQL
- Pydantic
- LangChain
- OpenAI, Anthropic, Groq, and LangChain dependencies
- Docker and Docker Compose
- React and TypeScript metadata
- Pytest

## Current Limitations

- The job-search agent currently uses mock listings rather than a verified live job provider.
- Some resume-analysis outputs are demonstration data.
- The visible frontend is not a complete runnable React application: it contains metadata and selected source files rather than a full established dashboard tree.
- External API credentials must be supplied through environment variables.
- The PostgreSQL database and external API providers require local or cloud configuration.

## Run the Backend Locally

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env
uvicorn app.main:app --reload
```

With Docker:

```bash
docker compose up -d
```

API documentation is exposed at `/docs` when the backend is running.
