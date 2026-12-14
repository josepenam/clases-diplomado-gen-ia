# anthropic-managed-agents

Un ejemplo mínimo de cómo **construir un agente en Claude Managed Agents**, la plataforma de
agentes hospedados de Anthropic, en vez de servirlo uno mismo.

En la lección 2 el stack completo era nuestro: FastAPI, Docker, fly.io. Acá la plataforma
hospeda las tres piezas del agente, desacopladas:

- **La sesión**: un log de eventos append-only en el servidor. Es la única pieza permanente;
  sobrevive a tu proceso, a tu notebook y a la ventana de contexto.
- **El cerebro**: Claude y el loop del agente. Sin estado, desechable.
- **Las manos**: un sandbox en la nube donde el agente ejecuta código. Se crea por demanda y
  desaparece al terminar.

Como el estado vive en la sesión, cualquier cliente puede conectarse, retomar o reproducir una
conversación. Armar el agente son tres llamadas de API:
`environments.create` → `agents.create` → `sessions.create`.

## Qué construye

Un **"Analista Económico Chile"** que responde con datos duros *ejecutando Python* contra
[mindicador.cl](https://mindicador.cl/api) (API pública y gratuita: UF, dólar observado, UTM,
IPC, IMACEC…) y usa `web_search`/`web_fetch` para el contexto (noticias, causas). Los informes
que escribe en `/mnt/session/outputs/` se descargan con la Files API.

- **Modelo:** Claude Sonnet 5.5 (`claude-sonnet-5-5`).
- **Red del ambiente:** `unrestricted`. El sandbox y las herramientas web pueden llegar a
  cualquier host, así que no pongas secretos ni archivos privados en el sandbox. Con red
  `limited`, `web_search` y `web_fetch` solo ven los hosts de `allowed_hosts` (está comentado en
  `agent.py`).

| Pieza | Dónde | Qué es |
|---|---|---|
| `agent.py` | esta carpeta | aprovisionamiento (`provision()`) y funciones de sesión |
| `agent_config.json` | esta carpeta (ignorado por git) | ids del agente y del ambiente, guardados al aprovisionar |
| `Test_managed_agent_sessions.ipynb` | esta carpeta | la lección: consumir el agente a través de sesiones |
| `app.py` | esta carpeta | opcional: una UI web mínima para chatear con el agente |

## Configuración

Necesitas una **`ANTHROPIC_API_KEY`** de una organización con saldo. Copia `.env.example` a
`.env` (en esta carpeta o en la raíz de la clase) y complétala:

```
ANTHROPIC_API_KEY=<tu-llave>
LANGSMITH_API_KEY=<opcional, para trazas y evals>
```

`agent.py` lee la llave del `.env` antes que del entorno, para que una llave antigua en tu
terminal o en VS Code no la tape.

Las dependencias (`anthropic`, `langsmith`, `python-dotenv`, `ipykernel`) están en el entorno uv
de la clase:

```bash
cd class_3_5_deployment
uv sync
uv run python -m ipykernel install --user --name clase-3-5 --display-name "Python (clase 3.5)"
```

En el selector de kernel del notebook elige **"Python (clase 3.5)"**. Un
`ModuleNotFoundError: No module named 'anthropic'` significa que el kernel elegido es otro.

## Aprovisionar (una vez)

```bash
uv run python leccion3_anthropic_managed_agents/agent.py
```

Crea el ambiente (sandbox) y el agente, y guarda sus ids en `agent_config.json`. Al volver a
correrlo reutiliza esos ids, salvo que el archivo venga de otra configuración (otro modelo u otra
red) o que el agente no exista con tu llave actual: en esos casos aprovisiona uno nuevo. La
primera celda del notebook también llama a `agent.provision()`, así que este paso es opcional.

Todo lo demás (crear sesiones, ver los eventos, retomar, descargar informes) pasa en el
notebook. Córrelo desde **esta carpeta**, para que `import agent` funcione:

```bash
uv run --with jupyterlab jupyter lab leccion3_anthropic_managed_agents/Test_managed_agent_sessions.ipynb
```

## Limpieza

Las sesiones consumen tokens mientras trabajan; la celda de limpieza del notebook borra la
sesión de demo (`delete_session`). Mantener el agente y el ambiente no cuesta nada.

## Referencias

- Workshop en que se basa la lección: [anthropics/cwc-workshops](https://github.com/anthropics/cwc-workshops)
  (`ship-your-first-managed-agent` para los patrones en Python y `research-desk` para el
  escritorio de research multiagente completo).
- Contenido de las láminas: [`SLIDES.md`](SLIDES.md).
