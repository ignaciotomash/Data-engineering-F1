# Pipeline de Datos y ML de Fórmula 1 — Temporada 2026

Pipeline ELT de punta a punta diseñado para extraer sesiones de la temporada 2026 desde la API pública **OpenF1**, persistir los datos crudos de forma inmutable en **Apache Parquet** (*capa Bronze*), modelarlos analíticamente con **dbt Core** sobre **DuckDB** (*staging → marts*) y entrenar un modelo de **LightGBM** que estime la probabilidad de victoria por piloto.

El proyecto cubre exclusivamente la temporada 2026 porque el cambio reglamentario reduce el poder explicativo de temporadas anteriores.

## Arquitectura y Flujo

```mermaid
flowchart LR
    A["OpenF1 REST API"] --> B["data/raw/ (Parquet)<br/>Capa Bronze particionada"]
    B --> C["DuckDB<br/>data/f1.duckdb"]
    C --> D["dbt Core<br/>staging → marts"]
    D --> E["Features ML<br/>LightGBM"]
```

```text
OpenF1 API ──► data/raw (Parquet) ──► DuckDB ──► dbt (staging → marts) ──► features ──► modelo ML
             └──────── Etapa 1 ────────┘         └──── Etapa 2 ────┘       └────── Etapa 3 ──────┘
```

## Stack Técnico

| Capa | Tecnología | Propósito |
|---|---|---|
| Ingesta | Python, `requests` | Cliente HTTP con *rate limiting* (30 req/min), *retries* y *backoff* exponencial |
| Almacenamiento crudo | Apache Parquet (`pyarrow`, `pandas`) | Capa *Bronze* inmutable particionada por temporada y evento |
| Motor analítico | DuckDB | Base analítica columnar local en un único archivo (`data/f1.duckdb`) |
| Transformación | dbt Core + `dbt-duckdb` | Limpieza (*staging*), modelo dimensional (*marts*) y *features* |
| Machine Learning | `scikit-learn`, `lightgbm` | Entrenamiento y predicción de probabilidades por piloto |

## Fuente de Datos y Decisión de Diseño

Se utiliza **[OpenF1](https://openf1.org)** (`api.openf1.org`), API pública sin autenticación con datos de sesiones (`drivers`, `session_result`, `laps`, `stints`, `pit`, `weather` y `starting_grid`).

**¿Por qué no FastF1?** El diseño original contemplaba FastF1, pero desde la versión 3.9 los datos de vueltas y clima pasaron a requerir suscripción paga a F1 TV. Migrar a OpenF1 y persistir datos crudos apenas se extraen mitiga el *riesgo de proveedor*: si una API externa cambia sus condiciones, la capa *Bronze* histórica permanece intacta y reproducible.

## Estructura del Repositorio

| Carpeta | Contenido | Etapa |
|---|---|---|
| `ingestion/` | Extracción desde OpenF1 (`extract.py`) y futura carga Parquet → DuckDB | 1 |
| `f1_dbt/` | Proyecto dbt (*staging*, *marts* y *features* de ML) | 2–3 |
| `ml/` | Entrenamiento y predicción de modelos | 3 |
| `docs/` | Plan técnico (`plan_f1_data_engineering.md`) y marco teórico | — |
| `data/raw/` *(ignorado en Git)* | Parquet crudo particionado: `data/raw/<tabla>/season=2026/event=<evento>/` | 1 |
| `data/f1.duckdb` *(ignorado en Git)* | Base de datos analítica local reconstruible | 1–3 |

**Principios aplicados:**
- **Una carpeta por etapa:** la estructura sigue exactamente el flujo de los datos.
- **Datos fuera de Git:** Git versiona código e infraestructura analítica, no artefactos binarios reproducibles.
- **Separación *raw* vs. *clean*:** toda transformación ocurre aguas abajo en DuckDB/dbt, permitiendo reprocesar desde datos crudos sin volver a consultar la API.

## Preparación del Entorno

Requiere Python 3.11+ (probado en Python 3.13).

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Para probar el módulo de extracción implementado en la Etapa 1 (`ingestion/extract.py`):

```powershell
.venv\Scripts\python.exe -m ingestion.extract
```

## Estado de Implementación

- [x] **Etapa 0 — Entorno y arquitectura:** repositorio Git, dependencias fijadas (`requirements.txt`), estructura por etapas, selección de OpenF1 y documentación técnica.
- [ ] **Etapa 1 — Ingesta:** cliente HTTP OpenF1 implementado (`ingestion/extract.py` con control de *rate limit*, reintentos y *backoff* exponencial); pendiente persistencia Parquet y carga a DuckDB.
- [ ] **Etapa 2 — Modelado analítico con dbt:** pendiente (carpeta `f1_dbt/` preparada).
- [ ] **Etapa 3 — Machine Learning:** pendiente (carpeta `ml/` preparada).

<details>
<summary>🇬🇧 English Summary</summary>

End-to-end ELT and Machine Learning pipeline for the 2026 Formula 1 season:
- **Ingestion (Stage 1 — in progress):** `ingestion/extract.py` pulls Qualifying and Race endpoints (`drivers`, `session_result`, `laps`, `stints`, `pit`, `weather`, `starting_grid`) from the public OpenF1 API with explicit rate limiting (2.1s/req), retries, and exponential backoff.
- **Storage & Modeling (Stage 2 — planned):** Immutable partitioned Parquet *Bronze* layer → DuckDB → dbt Core (`staging` → `marts`).
- **ML (Stage 3 — planned):** Feature engineering and LightGBM win-probability model.

Chose OpenF1 over FastF1 v3.9+ to mitigate vendor lock-in / paid subscription constraints while keeping raw ingested data immutable and decoupled from downstream transformations.

</details>
