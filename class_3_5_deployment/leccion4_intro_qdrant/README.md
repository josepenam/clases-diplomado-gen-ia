# intro-qdrant · Tarea (RAG en producción)

La semilla de la tarea: las piezas de un **pipeline RAG de producción** sobre una base de datos
vectorial administrada (**Qdrant Cloud**). Los estudiantes la extienden en la tarea final de tres
semanas, conectando esta recuperación a la API servida en la lección 2 (enunciado en
`../deck/Tarea_RAG.pptx`).

## Qué hace

`intro_qdrant.ipynb` recorre el ciclo carga → recuperación completo:

1. **Chunking**: parte `trump_speech.txt` con `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`).
2. **Embeddings**: OpenAI `text-embedding-3-large`.
3. **Carga**: sube los vectores a una colección de **Qdrant Cloud** (`QdrantVectorStore.from_documents`).
4. **Consulta**: `similarity_search` sobre la colección existente.

## Configuración

Necesitas tres llaves: **`QDRANT_API_KEY`** y **`QDRANT_URL`** (crea un cluster gratuito en
[cloud.qdrant.io](https://cloud.qdrant.io)) y **`OPENAI_API_KEY`**.

- **Colab (el camino en clase):** la primera celda instala los paquetes con las versiones fijas
  de la clase; agrega las tres llaves como **secretos** de Colab y corre de arriba a abajo.
- **Local:** usa el entorno uv de la clase. Pon las llaves en un `.env` aquí o en la raíz de la
  clase (`class_3_5_deployment/.env`) y luego:
  ```bash
  cd ..                       # class_3_5_deployment/
  cp .env.example .env        # QDRANT_API_KEY, QDRANT_URL, OPENAI_API_KEY
  uv sync
  uv run --with jupyterlab jupyter lab leccion4_intro_qdrant/intro_qdrant.ipynb
  ```
  (Kernel: **Python (clase 3.5)**; el README de la clase explica cómo registrarlo.)

## Archivos

| Archivo | Qué es |
|---|---|
| `intro_qdrant.ipynb` | el notebook (pensado para Colab, corre también en local) |
| `trump_speech.txt` | corpus de ejemplo para chunking y embeddings |
| `.env.example` | plantilla de las tres llaves |
