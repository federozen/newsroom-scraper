# NewsRoom Scraper

App para scrapear titulares deportivos con capa de IA.

## Deploy en Railway

1. Subí este repo a GitHub
2. Entrá a [railway.app](https://railway.app) → New Project → Deploy from GitHub repo
3. Seleccioná el repo → Railway detecta el Dockerfile automáticamente
4. Listo — en ~3 minutos tenés una URL pública

## Desarrollo local

```bash
cd backend
pip install -r requirements.txt
playwright install chromium
uvicorn main:app --reload --port 8000
```

Abrir: http://localhost:8000
