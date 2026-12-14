# Contribuir a Heimerdinger

Guía breve para colaborar. Para más contexto del proyecto, ver el [README](README.md).

## Montar el entorno

Requisitos: Python 3.11+, MongoDB, Ollama (con un modelo descargado), una API key de Riot y Node.js (solo para el frontend web).

```bash
git clone <repo-url> && cd heimerdinger

# Variables de entorno (completar RIOT_API_KEY y MONGO_URI)
cp config/.env.example .env

# Backend
pip install -r requirements.txt
pip install sentence-transformers chromadb   # opcional (embeddings)

# MongoDB local (opcional)
docker run -d -p 27017:27017 --name mongodb mongo:7

# API
uvicorn app.main:app --reload
```

Frontend web (`frontend/`):

```bash
cd frontend
npm install
npm run dev
```

## Tests y linters

Antes de abrir un PR, asegurate de que todo pasa:

```bash
pytest tests/                 # backend
cd frontend && npm run lint && npm test && npm run build   # frontend
```

Si cambiás comportamiento, escribí o actualizá los tests primero.

## Ramas

- `main` es la rama estable; no se commitea directo sobre ella.
- Creá una rama por cambio a partir de `main`, con nombre descriptivo (por ejemplo `feat/coach-chat`, `fix/ingest-filter`, `docs/contributing`).

## Commits

Mensajes cortos y claros, en el estilo del historial ([Conventional Commits](https://www.conventionalcommits.org/)): `feat(api): ...`, `fix(coach): ...`, `docs: ...`, `chore: ...`. Commits pequeños y enfocados.

## Pull Requests

1. Sincronizá tu rama con `main`.
2. Verificá que tests y linters pasan.
3. Abrí el PR contra `main` describiendo qué cambia, cómo se probó y dudas abiertas.
4. Mantené el PR acotado; cambios no relacionados van en PRs separados.

No subas secretos (`.env`, API keys) ni datos locales (por ejemplo `chromadb_store`).
