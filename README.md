# Odyssei-ai

## Configuración inicial (Backend)

Requisitos: Python 3.12 (misma versión que el CI).

Entra en `backend/` y crea el entorno virtual:

```bash
cd backend
python -m venv .venv
```

Activa el entorno virtual según tu terminal (debe aparecer `(.venv)` al principio de la línea):

- **WSL / Linux / macOS:** `source .venv/bin/activate`
- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`

Actualiza `pip` e instala las dependencias del proyecto:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Ejecutar la API en local

Con `(.venv)` activo dentro de `backend/`:

```bash
uvicorn app.main:app --reload
```

- Health check: `http://127.0.0.1:8000/health`
- Documentación interactiva: `http://127.0.0.1:8000/docs`

## Tests y CI

Antes de hacer `git push` o abrir una Pull Request, es buena práctica ejecutar los tests en local —y el linter cuando lo añadamos— para detectar errores antes de subir cambios (y no malgastar los servidores de github). Después, el CI vuelve a comprobarlo automáticamente.

Con `(.venv)` activo dentro de `backend/`:

```bash
python -m pytest
```

*(Cuando incorporemos un linter, se añadirá aquí su comando para pasarlo también en local).*

Estos mismos controles se ejecutan automáticamente en GitHub Actions (`.github/workflows/ci.yml`) en cada `push` y `pull_request` hacia `main`. Si se añade una nueva librería al proyecto, recuerda añadirla también a `backend/requirements.txt`.