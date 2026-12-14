FROM python:3.12-slim

# uv instala las dependencias igual que en local. Copiamos solo su binario
# desde la imagen oficial (versión fija, para builds reproducibles).
COPY --from=ghcr.io/astral-sh/uv:0.11.6 /uv /uvx /bin/

WORKDIR /code

# Primero las dependencias: esta capa queda en caché mientras no cambie uv.lock.
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project

# Después el código de la app.
COPY ./app ./app

# El entorno que creó uv (/code/.venv) va primero en el PATH.
ENV PATH="/code/.venv/bin:$PATH"

EXPOSE 8080

# fly.io envía el tráfico al internal_port de fly.toml (8080). PORT permite
# cambiar el puerto en otras plataformas sin tocar la imagen.
CMD ["sh", "-c", "exec uvicorn app.server:app --host 0.0.0.0 --port ${PORT:-8080}"]
