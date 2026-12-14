# docker-python-helloworld

Un "hola mundo" de Python dentro de Docker. Muestra lo simple que es construir un contenedor
que corre una app de Python mínima; con este ciclo claro, se aplica igual a apps más grandes
(la lección 2).

## Correr el código directo

No tiene dependencias (`requirements.txt` está vacío a propósito), así que basta Python 3.12:

```bash
python main.py
```

## Correr el código dentro de un contenedor

Construir la imagen:

```bash
docker build . -t hello-docker
```

Correr el contenedor:

```bash
docker run hello-docker        # → "Hello Docker world! This is a test"
```

El `Dockerfile` parte de `python:3.12-slim`, instala `requirements.txt` con pip, copia
`main.py` y lo define como punto de entrada.
