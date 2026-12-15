# Módulo 3 · Clase 5 — Deployment

Diplomado de Extensión en IA Generativa para Organizaciones.

Esta clase enseña a sacar un prototipo de GenAI del notebook y **ponerlo en producción como
API**: se containeriza con Docker, se sirve una cadena de LangChain sobre HTTP con FastAPI y se
despliega en la nube (fly.io) con CI. Después se contrasta con un agente hospedado por Anthropic
(Claude Managed Agents) y se cierra con una tarea de tres semanas: extender la API servida a un
sistema RAG sobre una base de datos vectorial administrada (Qdrant Cloud o Pinecone).

---

## Objetivos de aprendizaje

Al terminar la clase, el estudiante puede:

1. Explicar por qué un modelo en local es el inicio y no el final: arquitectura monolítica vs.
   distribuida, y qué cambia al desplegar (latencia, disponibilidad, costo, escalabilidad, seguridad).
2. Leer una API REST: endpoint, método, parámetros y códigos de respuesta.
3. Containerizar una app de Python con **Docker** (Dockerfile → imagen → contenedor).
4. Servir una cadena de LangChain como API HTTP con **FastAPI** y probarla en el playground
   Swagger que trae FastAPI (`/docs`).
5. Desplegar esa API en **fly.io**, con los secretos fuera de la imagen, y redesplegar con
   **GitHub Actions**.
6. Consumir la API desplegada desde código (HTTP normal y streaming).
7. Construir un agente en una **plataforma administrada** (Claude Managed Agents), con ejecución
   de código en sandbox, búsqueda web y **sesiones** durables en el servidor, y compararlo con
   hospedarlo uno mismo.
8. (Tarea) Armar un pipeline RAG de producción: chunking → embeddings → **Qdrant Cloud** o
   **Pinecone** → recuperación, servido desde la API de la lección 2.

## Requisitos

- **Docker Desktop** instalado.
- **uv** instalado (`brew install uv` o ver [docs.astral.sh/uv](https://docs.astral.sh/uv/)). uv
  instala Python 3.12 solo si no lo tienes.
- Cuenta en **fly.io** con tarjeta registrada y `flyctl` instalado (`brew install flyctl`). Sin
  tarjeta, el plan gratuito detiene las máquinas a los pocos minutos.
- Cuenta de **GitHub** (para clonar el repo y, si quieres, para el CI).
- API keys: **OpenAI** (lecciones 2, 4 y 5), **Anthropic** con saldo en la organización (lección 3),
  **Qdrant Cloud** o **Pinecone** (tarea) y, opcional, **LangSmith** (trazas y evals de la lección 3).
  Qdrant Cloud pide un medio de pago incluso para el cluster gratuito; el plan Starter de Pinecone no.

---

## Estructura

```
class_3_5_deployment/
├── README.md                          ← este archivo
├── deck/
│   ├── deck_3_5_deployment.pptx       diapositivas de la clase
│   └── Tarea_RAG.pptx                 enunciado de la tarea (RAG)
├── leccion1_docker-hello-world/       LECCIÓN 1 · fundamentos de Docker
├── leccion2_serve-chain-api/          LECCIÓN 2 · cadena como API con FastAPI → fly.io (entorno uv propio)
│   └── Test_remote_langchain_client.ipynb   consumir la API desplegada (HTTP + streaming)
├── leccion3_anthropic_managed_agents/ LECCIÓN 3 · un agente hospedado en Claude Managed Agents
│   └── Test_managed_agent_sessions.ipynb    consumir el agente a través de sesiones
├── leccion4_intro_qdrant/             LECCIÓN 4 (tarea) · RAG de producción sobre Qdrant Cloud
│   ├── intro_qdrant.ipynb                   cargar y consultar una colección en Qdrant Cloud
│   └── trump_speech.txt                     corpus de ejemplo
├── leccion5_intro_pinecone/           LECCIÓN 5 (tarea) · el mismo RAG sobre Pinecone, sin tarjeta
│   ├── intro_pinecone.ipynb                 crear, cargar y consultar un índice en Pinecone
│   └── trump_speech.txt                     el mismo corpus de la lección 4
├── pyproject.toml · uv.lock           entorno uv de los notebooks (lecciones 3, 4 y 5)
├── requirements.txt                   espejo de ese entorno para Google Colab
└── .env.example                       plantilla de las llaves (copiar a .env)
```

Cada lección corresponde a un paso del deck.

## Entornos

Todo se instala con **uv**, con versiones fijas (`==`) y Python 3.12. Hay dos entornos:

| Entorno | Dónde | Para qué |
|---|---|---|
| Clase | `class_3_5_deployment/` (`pyproject.toml` + `uv.lock`) | notebooks de las lecciones 3, 4 y 5: `anthropic`, `langsmith`, LangChain, `langchain-qdrant`, `qdrant-client`, `langchain-pinecone`, `pinecone` |
| App servida | `leccion2_serve-chain-api/` (`pyproject.toml` + `uv.lock` propios) | la API de FastAPI; es lo que va dentro de la imagen de Docker y a fly.io |

La app servida tiene su propio entorno porque se despliega sola: su imagen lleva solo lo que
necesita la API.

Para instalar el entorno de la clase y registrar su kernel de Jupyter (una sola vez):

```bash
cd class_3_5_deployment
uv sync
uv run python -m ipykernel install --user --name clase-3-5 --display-name "Python (clase 3.5)"
```

En VS Code o Jupyter elige el kernel **"Python (clase 3.5)"**. Si aparece
`ModuleNotFoundError: No module named 'anthropic'`, el kernel elegido es otro. En Colab, la
primera celda de cada notebook instala las mismas versiones (`requirements.txt`).

---

## Lección 1 — `leccion1_docker-hello-world/`  *(deck: "Paso 1: Docker")*

El ejemplo mínimo de Docker: un script de Python que imprime una línea y su `Dockerfile`. Sirve
para ver el ciclo build → run antes de aplicarlo a una app real.

```bash
cd leccion1_docker-hello-world
docker build . -t hello-docker
docker run hello-docker        # → "Hello Docker world! This is a test"
```

La imagen base es **`python:3.12-slim`** y `requirements.txt` está vacío a propósito.

## Lección 2 — `leccion2_serve-chain-api/`  *(deck: "Paso 2: Servir modelo vía API")*

Un servicio FastAPI que expone una cadena de resumen de LangChain (LCEL, `prompt | llm`).
Endpoints: `GET /` (health) · `POST /summarize` · `POST /summarize/stream` (SSE) · `GET /docs`
(playground).

```bash
cd leccion2_serve-chain-api
cp .env.example .env            # agrega tu OPENAI_API_KEY
uv sync
uv run uvicorn app.server:app --reload --port 8000
# → abre http://localhost:8000/docs y prueba POST /summarize
```

En Docker: `docker build . -t serve-chain-api` y luego
`docker run --env-file .env -p 8080:8080 serve-chain-api` → http://localhost:8080/docs.
La imagen instala las dependencias con uv desde el mismo `uv.lock`.

Para consumirla desde código está `Test_remote_langchain_client.ipynb` (ver *Notebooks cliente* más abajo).

## Paso 3 — Desplegar en fly.io  *(deck: "Paso 3: Deployar API")*

El repo trae el `fly.toml` de la app del profesor (`serve-chain-api-diplomado`, región `gru`,
`internal_port = 8080`, máquinas que se apagan sin tráfico). Los nombres de app en fly.io son
globales, así que cada estudiante crea la suya copiando esa configuración:

```bash
cd leccion2_serve-chain-api
fly auth login
fly launch --copy-config --name serve-chain-api-<tu-nombre> --ha=false --no-deploy
fly secrets set OPENAI_API_KEY=<tu-llave>      # o: fly secrets import < .env
fly deploy
fly ips list                                   # si sale vacío, asigna las IPs públicas:
fly ips allocate-v6
fly ips allocate-v4 --shared                   # la compartida es gratis; la dedicada se cobra
# → https://serve-chain-api-<tu-nombre>.fly.dev/docs
```

`fly launch` reescribe el `fly.toml` con el nombre de tu app. La primera llamada después de un
rato sin tráfico tarda unos segundos: con `min_machines_running = 0` la máquina se apaga sola y
"despierta" con el primer request. Los secretos se inyectan en la máquina al arrancar; nunca van
dentro de la imagen.

**Si la app no tiene URL pública.** Desde diciembre de 2026 el primer deploy de una app nueva
puede terminar sin IPs públicas: el dashboard muestra "This app has no IP addresses" y la URL
`.fly.dev` no responde. Revisa con `fly ips list` y, si sale vacío, asigna una IPv6 y una IPv4
compartida con los comandos de arriba. Durante los 5 a 6 minutos siguientes cerca de la mitad de
los requests puede fallar en el handshake TLS mientras las IPs se propagan; no es un error de la
app.

**CI con GitHub Actions.** `leccion2_serve-chain-api/.github/workflows/fly-deploy.yml` corre
`flyctl deploy` en cada push a `main`. GitHub solo lee workflows en la raíz del repositorio, así
que funciona cuando la carpeta `leccion2_serve-chain-api/` es la raíz de tu propio repo, con tu
`fly.toml` commiteado y un secreto `FLY_API_TOKEN` (créalo con `fly tokens create deploy`).

## Lección 3 — `leccion3_anthropic_managed_agents/`  *(deck: "Paso 4: Managed Agents")*

El contrapunto de la lección 2: en vez de servir el modelo nosotros, **Anthropic hospeda el
agente completo**: el cerebro (el loop del agente), las manos (un sandbox en la nube que ejecuta
código) y una **sesión** durable en el servidor (un log de eventos append-only, la única pieza
permanente). El agente de ejemplo es un *"Analista Económico Chile"* que consulta la API pública
de **mindicador.cl** (UF, dólar, UTM, IPC) ejecutando Python, y usa `web_search`/`web_fetch` para
el contexto. Corre sobre **Claude Sonnet 5.5**, en un ambiente con red `unrestricted`.

```bash
cd leccion3_anthropic_managed_agents
cp .env.example .env            # agrega ANTHROPIC_API_KEY (y LANGSMITH_API_KEY si quieres trazas)
cd .. && uv sync
uv run python leccion3_anthropic_managed_agents/agent.py   # aprovisiona una vez (ambiente + agente)
```

La lección se hace en `Test_managed_agent_sessions.ipynb`: crear una sesión, ver sus eventos,
descargar el informe del agente y **retomar la misma conversación después de reiniciar el
kernel** (el estado vive en la sesión del servidor, no en el cliente). Al final se trazan los
turnos con LangSmith y se corre un `evaluate(...)` con tres evaluadores. Contenido de las
láminas: `leccion3_anthropic_managed_agents/SLIDES.md`.

## Lección 4 (tarea) — `leccion4_intro_qdrant/`  *(deck: "Tarea: Deployar RAG")*

Un notebook pensado primero para Colab con las piezas de un RAG de producción: leer
`trump_speech.txt` → chunking con `RecursiveCharacterTextSplitter` → embeddings con OpenAI
`text-embedding-3-large` → subir a una colección de **Qdrant Cloud** → búsqueda por similitud.
Es la semilla de la tarea de tres semanas, que la lleva a la API de la lección 2 (enunciado en
`deck/Tarea_RAG.pptx`).

- **Colab:** la primera celda instala los paquetes; agrega `QDRANT_API_KEY`, `QDRANT_URL` y
  `OPENAI_API_KEY` como secretos de Colab y corre de arriba a abajo.
- **Local:** usa el entorno de la clase.
  ```bash
  cp .env.example .env            # QDRANT_API_KEY, QDRANT_URL, OPENAI_API_KEY
  uv sync
  uv run --with jupyterlab jupyter lab leccion4_intro_qdrant/intro_qdrant.ipynb
  ```

## Lección 5 (tarea) — `leccion5_intro_pinecone/`

El mismo ejemplo de la lección 4 con **Pinecone**, para quien no quiera registrar una tarjeta en
Qdrant Cloud. El notebook crea el índice desde el código (dimensión 3072, métrica coseno, AWS
`us-east-1`), carga los mismos chunks, espera a que los vectores aparezcan (Pinecone tiene
consistencia eventual) y hace la misma consulta. Solo necesita `PINECONE_API_KEY` y `OPENAI_API_KEY`.

- **Colab:** agrega las dos llaves como secretos y corre de arriba a abajo.
- **Local:**
  ```bash
  cp leccion5_intro_pinecone/.env.example leccion5_intro_pinecone/.env   # PINECONE_API_KEY, OPENAI_API_KEY
  uv sync
  uv run --with jupyterlab jupyter lab leccion5_intro_pinecone/intro_pinecone.ipynb
  ```

## Notebooks cliente

- **`leccion2_serve-chain-api/Test_remote_langchain_client.ipynb`**: consume la API desplegada
  con `requests` (no hace falta LangChain del lado del cliente). **Método 1**, un `POST
  /summarize` normal; **método 2**, el streaming de `POST /summarize/stream` (SSE). Apunta a la
  app del profesor en fly.io; cámbiala por la tuya o por `localhost`.
- **`leccion3_anthropic_managed_agents/Test_managed_agent_sessions.ipynb`**: consume el agente
  **a través de sesiones** con el SDK `anthropic`: crea una sesión, muestra sus eventos (el
  sandbox ejecutando código contra mindicador.cl), descarga el informe que el agente escribe en
  `/mnt/session/outputs/` y lista, reproduce y retoma la sesión desde el log del servidor.

## Secretos

**Nunca commitees un `.env` real.** Cada proyecto trae un `.env.example`: cópialo a `.env` y
completa tus llaves. Los `.env` están en el `.gitignore` de la raíz y de cada lección. En
producción los secretos se inyectan desde la plataforma (`fly secrets set ...` o
`fly secrets import < .env`) y nunca se copian a la imagen: el `.dockerignore` de la lección 2
excluye el `.env`.
