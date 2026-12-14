# intro-pinecone · Alternativa a Qdrant Cloud para la tarea

El mismo pipeline RAG de la lección 4, con **Pinecone** como base de datos vectorial administrada.
Qdrant Cloud ahora pide un medio de pago para crear incluso el cluster gratuito; el plan Starter
de Pinecone es gratis y solo pide tarjeta para pasar a un plan pagado. Los estudiantes que no quieran
registrar una tarjeta en Qdrant pueden hacer la tarea con Pinecone (enunciado en `../deck/Tarea_RAG.pptx`).

## Qué hace

`intro_pinecone.ipynb` recorre el ciclo carga → recuperación completo:

1. **Índice**: crea un índice serverless en AWS `us-east-1` con dimensión 3072 y métrica coseno.
2. **Chunking**: parte `trump_speech.txt` con `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`).
3. **Embeddings**: OpenAI `text-embedding-3-large`.
4. **Carga**: sube los vectores al índice (`PineconeVectorStore.from_documents`) y espera a que aparezcan.
5. **Consulta**: `similarity_search` sobre el índice existente, con la misma pregunta que en Qdrant.

## Qué cambia respecto de Qdrant

| | Qdrant Cloud (lección 4) | Pinecone (esta lección) |
|---|---|---|
| Llaves | `QDRANT_URL` y `QDRANT_API_KEY` | `PINECONE_API_KEY` |
| En la consola | se crea el cluster | solo se crea la API key; el índice lo crea el notebook |
| Dimensión | se toma de los embeddings | se declara al crear el índice (3072 para `text-embedding-3-large`) |
| Nombre | `trump_speech` | `trump-speech` (Pinecone no acepta `_`) |
| Después de cargar | se consulta al terminar la carga | los vectores tardan unos segundos en aparecer en las búsquedas |
| Plan gratis | 1 cluster de 1 GB de RAM y 4 GB de disco; pide tarjeta | 2 GB y hasta 5 índices en AWS `us-east-1`; sin tarjeta |

## Configuración

Necesitas dos llaves: **`PINECONE_API_KEY`** (crea la cuenta en [app.pinecone.io](https://app.pinecone.io)
y una llave en **API Keys**) y **`OPENAI_API_KEY`**.

- **Colab (el camino en clase):** la primera celda instala los paquetes con las versiones fijas
  de la clase; agrega las dos llaves como **secretos** de Colab y corre de arriba a abajo.
- **Local:** usa el entorno uv de la clase. Pon las llaves en un `.env` aquí o en la raíz de la
  clase (`class_3_5_deployment/.env`) y luego:
  ```bash
  cd ..                       # class_3_5_deployment/
  cp leccion5_intro_pinecone/.env.example leccion5_intro_pinecone/.env   # PINECONE_API_KEY, OPENAI_API_KEY
  uv sync
  uv run --with jupyterlab jupyter lab leccion5_intro_pinecone/intro_pinecone.ipynb
  ```
  (Kernel: **Python (clase 3.5)**; el README de la clase explica cómo registrarlo.)

`langchain-pinecone` 0.2.13 exige `pinecone` < 8, por eso la clase fija `pinecone==7.3.0`.

## Archivos

| Archivo | Qué es |
|---|---|
| `intro_pinecone.ipynb` | el notebook (pensado para Colab, corre también en local) |
| `trump_speech.txt` | el mismo corpus de la lección 4 |
| `.env.example` | plantilla de las dos llaves |
