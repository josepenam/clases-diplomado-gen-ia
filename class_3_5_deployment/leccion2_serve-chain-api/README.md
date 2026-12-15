# serve-chain-api

Un ejemplo mínimo de cómo **servir una cadena simple de LangChain como API HTTP** y desplegarla.

Toma el tipo de cadena que normalmente corre dentro de un notebook y la pone detrás de un
endpoint web real con **FastAPI**, para que cualquier cliente (un navegador, `curl`, otra app)
pueda llamarla. Para **agentes** con estado, el camino actual es
[LangGraph](https://langchain-ai.github.io/langgraph/) (`langgraph dev`); el patrón de FastAPI de
este ejemplo sirve para cualquier modelo que quieras poner detrás de HTTP.

## Qué hace

`app/server.py` arma una cadena LCEL (`prompt | llm`) y la expone con FastAPI:

| Ruta | Método | Para qué |
|---|---|---|
| `/` | GET | Health check |
| `/summarize` | POST | Resume el texto que llega en el body JSON |
| `/summarize/stream` | POST | Transmite el resumen token a token (SSE) |
| `/docs` | GET | Swagger UI interactivo: el "playground" |

## Configuración

Crea un `.env` (copia `.env.example`) con tu llave:

```
OPENAI_API_KEY=<tu-llave>
```

## Correr en local

Esta carpeta tiene su propio entorno uv (`pyproject.toml` + `uv.lock`, Python 3.12):

```bash
uv sync
uv run uvicorn app.server:app --reload --port 8000
```

Abre **http://localhost:8000/docs** y prueba `POST /summarize`, o desde la terminal:

```bash
curl -X POST http://localhost:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{"text": "Texto largo para resumir..."}'
```

## Correr en Docker

```bash
docker build . -t serve-chain-api
docker run --env-file .env -p 8080:8080 serve-chain-api
```

Abre **http://localhost:8080/docs**. El `Dockerfile` copia el binario de uv e instala las
dependencias con `uv sync --locked`, desde el mismo `uv.lock` que usas en local.

## Desplegar en fly.io

El `fly.toml` del repo es el de la app del profesor (`serve-chain-api-diplomado`). Los nombres de
app son globales en fly.io, así que crea la tuya copiando esa configuración:

```bash
fly auth login
fly launch --copy-config --name serve-chain-api-<tu-nombre> --ha=false --no-deploy
fly secrets set OPENAI_API_KEY=<tu-llave>      # o: fly secrets import < .env
fly deploy
fly ips list                                   # si sale vacío, asigna las IPs públicas:
fly ips allocate-v6
fly ips allocate-v4 --shared                   # la compartida es gratis; la dedicada se cobra
```

`fly launch` reescribe `fly.toml` con el nombre de tu app; la configuración se mantiene:
región `gru` (São Paulo), `internal_port = 8080` (el puerto del `Dockerfile`) y máquinas que se
apagan sin tráfico (`auto_stop_machines = 'stop'`, `min_machines_running = 0`). Por eso la
primera llamada después de un rato tarda unos segundos. Tu API queda en
`https://serve-chain-api-<tu-nombre>.fly.dev/docs`.

**Si la app no tiene URL pública.** Desde diciembre de 2026 el primer deploy de una app nueva
puede terminar sin IPs públicas: el dashboard muestra "This app has no IP addresses" y la URL
`.fly.dev` no responde. Revisa con `fly ips list` y, si sale vacío, asigna una IPv6 y una IPv4
compartida con los comandos de arriba. Durante los 5 a 6 minutos siguientes cerca de la mitad de
los requests puede fallar en el handshake TLS mientras las IPs se propagan; no es un error de la
app.

fly.io pide una tarjeta registrada: sin tarjeta, el plan gratuito detiene las máquinas a los
pocos minutos.

### CI con GitHub Actions

`.github/workflows/fly-deploy.yml` redespliega en cada push a `main`. GitHub solo lee workflows en
la raíz del repositorio, así que úsalo cuando esta carpeta sea la raíz de tu propio repo. Necesita
tu `fly.toml` commiteado y un secreto `FLY_API_TOKEN` en el repo (créalo con
`fly tokens create deploy`).

## Consumirla desde un notebook

`Test_remote_langchain_client.ipynb` (en esta carpeta) llama a la API desplegada con `requests`,
sin LangChain del lado del cliente: **método 1**, un `POST /summarize` normal; **método 2**, el
streaming de `POST /summarize/stream` (SSE). Apunta a la app del profesor, con la opción
`localhost:8000` comentada, y avisa del arranque en frío de fly en la primera llamada.
