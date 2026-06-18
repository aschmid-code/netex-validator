# NeTEx Validator CH — Microservice

Validiert NeTEx XML-Dateien gegen das offizielle NeTEx 2.0 XSD-Schema.

## Endpunkte

| Methode | Pfad | Beschreibung |
|---------|------|--------------|
| GET | `/health` | Healthcheck |
| POST | `/validate` | XML-Datei validieren (multipart/form-data, field: `file`) |

## Antwort-Format

```json
{
  "valid": false,
  "filename": "meine-datei.xml",
  "error_count": 2,
  "duration_ms": 42,
  "errors": [
    { "line": 15, "col": 8, "message": "Element 'X' is not expected.", "level": "error" }
  ]
}
```

## Deployment auf Render.com (kostenlos)

1. Dieses Repo auf GitHub pushen: `aschmid-code/netex-validator`
2. [render.com](https://render.com) → New → Web Service → GitHub-Repo wählen
3. Render erkennt `render.yaml` automatisch → Deploy

URL nach Deployment: `https://netex-validator-ch.onrender.com`

## Lokaler Test

```bash
pip install -r requirements.txt
uvicorn main:app --reload
# POST http://localhost:8000/validate
```
