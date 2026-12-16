# leccion1_evaluacion_langsmith

**Evaluación de sistemas de LLMs con LangSmith**: crea un dataset, define evaluadores
(LLM-as-judge y de referencia), combínalos en una métrica compuesta y compara dos modelos.

Primera de las tres lecciones de la Clase 3.6. Aquí la evaluación vive **dentro de LangSmith**:
subes ejemplos, corres experimentos y revisas el feedback en la plataforma.

## Qué hace

| Paso | Detalle |
|---|---|
| Dataset | Sube `ejemplos_eval.csv` como dataset `Ejemplo manu` en LangSmith (evita duplicados). |
| Cadena base | `create_basic_llm(model)` = `ChatOpenAI().with_structured_output(MathAnswer)` (salidas estructuradas nativas). |
| Evaluadores | Tres de **código** (`resultado_correcto` con referencia, `respuesta_consistente` sin referencia, `n_pasos` numérico) y cuatro **LLM-as-judge** con `gpt-5.6-terra` (`razonamiento_correcto` con referencia, `responde_lo_preguntado`, `sin_datos_inventados` y `claridad_didactica` en escala 1 a 5). |
| Métrica compuesta | `calidad_tutor` = 0.5·resultado_correcto + 0.3·razonamiento_correcto + 0.2·claridad_didactica (llevada a 0–1). |
| Comparación | Corre `evaluate(...)` sobre `gpt-5.4-nano` vs `gpt-5.4-mini` con el auxiliar `run_experiment`, que prueba el modelo antes de lanzar el experimento. |
| Agente | El mismo `gpt-5.4-nano` con una herramienta `calcular` (`create_agent`), sobre el mismo dataset. Se evalúa **resultado** (`resultado_correcto`), **trayectoria** (`uso_calculadora`, `fiel_a_calculadora`) y **eficiencia** (`n_tool_calls`). |

## Requisitos
- Python 3.12 y [uv](https://github.com/astral-sh/uv).
- Cuenta de LangSmith (API key) y credenciales de OpenAI.

## Configuración
```bash
# 1. Copia la plantilla de secretos y completa tus llaves
cp .env.example .env          # edita OPENAI_API_KEY y LANGSMITH_API_KEY

# 2. Sincroniza el entorno (crea .venv con las dependencias fijadas)
UV_CACHE_DIR=.uv-cache uv sync --python 3.12
```
El `.env` real nunca se versiona (está en `.gitignore`). En Google Colab las llaves se leen
desde `google.colab.userdata` usando los mismos nombres.

## Ejecución local
```bash
# Registra el kernel de Jupyter para este entorno
uv run python -m ipykernel install --user \
  --name clase-3-6-l1 --display-name "Python (clase 3.6 · L1)"

# Abre el notebook
uv run --with jupyterlab jupyter lab evaluacion_de_agentes.ipynb
```
Ejecuta las celdas en orden: dependencias/variables → dataset → experimentos → agente → resultados.
Cada run incluye el feedback `calidad_tutor`, calculado automáticamente al cierre.

> `ejemplos_eval.csv` debe permanecer junto al notebook — el cuaderno lo lee desde el directorio actual.

## Referencias
- https://docs.langchain.com/langsmith/evaluate-llm-application
- https://docs.langchain.com/langsmith/code-evaluator
- https://docs.langchain.com/langsmith/llm-as-judge
- https://docs.langchain.com/langsmith/composite-evaluators
