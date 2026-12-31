<div align="center">

# Inflación en México (INPC)

**Análisis y visualización de la inflación en México con datos del Banco de Indicadores Económicos (BIE) de INEGI: contribuciones, subyacente, núcleo alternativo y frecuencia quincenal, en una librería tipada y un dashboard en Streamlit.**

[![CI](https://github.com/alanvaa06/Inflation_Mexico/actions/workflows/ci.yml/badge.svg)](https://github.com/alanvaa06/Inflation_Mexico/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-3776ab?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-ff4b4b?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-charts-3f4f75?logo=plotly&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![Datos](https://img.shields.io/badge/datos-INEGI%20BIE-0a6e3a)
![pre-commit](https://img.shields.io/badge/pre--commit-ruff%20%C2%B7%20nbstripout%20%C2%B7%20gitleaks-fab040?logo=pre-commit&logoColor=white)

[Características](#características) · [Arquitectura](#arquitectura) · [Inicio rápido](#inicio-rápido) · [Estructura](#estructura) · [Pruebas](#pruebas) · [Seguridad](#seguridad-y-manejo-del-token) · [Datos](#datos)

</div>

---

> **⚠️ Nota de seguridad:** este repositorio fue refactorizado tras detectar un
> token del INEGI expuesto en el historial. El token original fue rotado y la
> historia de git se reescribió para purgarlo. **Cualquier clon previo está
> obsoleto** — re-clona el repo.

## Características

| Área | Qué incluye |
|---|---|
| **Cliente BIE** | Cliente HTTP tipado con reintentos, caché y redacción de tokens en logs (`src/inflacion/inegi/`) |
| **Analítica** | Contribuciones MoM/YoY, descomposición de la subyacente (mercancías/servicios, alimentos/no-alimentos, educación/vivienda/otros) y detección de cambios atípicos |
| **Núcleo alternativo** | Media truncada y mediana ponderada de la sección transversal de YoY, con selectbox de universo y slider de % de recorte (5ta pestaña del dashboard) |
| **Banda Banxico** | Objetivo de 3% ± 1pp sombreado sobre la línea YoY del INPC general y la subyacente (pestaña Panorama) |
| **Frecuencia quincenal** | El cliente y el dashboard manejan los formatos `YYYY/MM` y `YYYY/MM/Q1\|Q2` del BIE; un radio en la barra lateral alterna Panorama entre mensual y quincenal (las demás pestañas requieren componentes con peso, sólo mensual) |
| **Dashboard** | Streamlit interactivo en español (`app/streamlit_app.py`) |
| **Notebook** | `Inflation_Analysis.ipynb` (18 celdas), ejecutivo: sólo importa la librería |
| **Calidad** | Suite `pytest` + `respx`, CI en GitHub Actions (Python 3.11 y 3.12) y `pre-commit` con `ruff`, `nbstripout` y `gitleaks` |

**Bug del notebook original (cell 56) corregido:** `others_list_100` ahora usa
`others_list / others_list.sum()` en lugar del `food_list` que se había colado por copy-paste.

## Arquitectura

```mermaid
flowchart LR
    A["API BIE de INEGI"] -->|"httpx + tenacity + caché"| B["inegi/client.py"]
    R["RNM de INEGI<br/>(ponderadores)"] --> P["data/ponderadores.py"]
    B --> C["data/pipeline.py<br/>inflacion refresh"]
    C -->|"parquet"| D[("data/ cache local")]
    P --> D
    D --> E["analytics/<br/>contribuciones · subyacente<br/>núcleo alt. · outliers"]
    E --> F["viz/charts.py"]
    F --> G["Dashboard Streamlit"]
    F --> H["Notebook"]
```

## Inicio rápido

```bash
git clone https://github.com/alanvaa06/Inflation_Mexico.git
cd Inflation_Mexico

python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

cp .env.example .env
# editar .env y poner tu INEGI_API_TOKEN
# obtenerlo en: https://www.inegi.org.mx/servicios/api_indicadores.html

# Descargar/generar cache local desde INEGI
inflacion refresh                       # mensual (471 series)
inflacion refresh --frequency quincenal # quincenal (~10 agregados de cabecera)

# Dashboard
streamlit run app/streamlit_app.py

# Notebook
jupyter lab Inflation_Analysis.ipynb
```

### Configuración

| Variable | Uso |
|---|---|
| `INEGI_API_TOKEN` | Token del BIE de INEGI; se carga desde `.env` o variable de entorno vía `pydantic-settings` (ver [`.env.example`](.env.example)) |

## Estructura

```
src/inflacion/
├── config.py            # carga INEGI_API_TOKEN desde .env (pydantic-settings)
├── inegi/
│   ├── client.py            # cliente httpx + tenacity + redacción de tokens
│   ├── series.py            # catálogo mensual (471 series, sin dependencia XLSX)
│   └── series_quincenal.py  # catálogo quincenal (~10 IDs cabecera)
├── data/
│   ├── ponderadores.py      # ponderadores oficiales INEGI + cache local normalizado
│   └── pipeline.py          # refresh_inpc / refresh_inpc_quincenal
├── analytics/
│   ├── contributions.py     # MoM / YoY / incidencias
│   ├── core_breakdown.py    # Mercancías/Servicios, Alimentos/NoAlim, Edu/Viv/Otros
│   ├── alt_core.py          # media truncada + mediana ponderada (núcleo alt.)
│   ├── distributions.py     # distribución por rangos de cambio YoY
│   ├── base_effect.py       # outliers (z-score expansivo)
│   └── zscore.py
├── viz/
│   └── charts.py            # incl. yoy_line_with_band (banda Banxico)
└── cli.py                   # `inflacion refresh [--frequency …]`

app/streamlit_app.py     # dashboard
tests/                   # pruebas unitarias
```

## Pruebas

```bash
python -m pytest -q          # 79 pruebas (en Windows: .venv/Scripts/python.exe -m pytest -q)
python3 -m ruff check src tests app
```

Pruebas marcadas como `@pytest.mark.live` consultan el BIE real (requieren
`INEGI_API_TOKEN`); por defecto se omiten.

## Seguridad y manejo del token

- El token siempre se carga desde `.env` o variable de entorno
  `INEGI_API_TOKEN` (vía `pydantic-settings`).
- El cliente registra URLs **sin** el token: cualquier UUID detectado en
  mensajes/excepciones se sustituye por `REDACTED`.
- `pre-commit` corre `gitleaks` y `nbstripout` para evitar fugas futuras.
- Si necesitas regenerar tu token: https://www.inegi.org.mx/servicios/api_indicadores.html

## Datos

- **Fuente primaria mensual/quincenal**: API BIE de INEGI (`inflacion refresh`).
- **Fuente primaria de canasta/ponderadores**: RNM de INEGI
  (`https://www.inegi.org.mx/rnm/index.php/catalog/1015/download/32034`).
- **Cache local generado**: `data/RelevantInflation.parquet`,
  `data/RelevantInflation_Q.parquet` y `data/ponderadores_inpc_official.parquet`.
- Los Excel históricos del repositorio ya no son requeridos para ejecutar la app.

### Frecuencia quincenal

INEGI publica el INPC cada 10 y 25 de mes. La app **descubre los IDs reales del
BIE automáticamente** la primera vez que pulsas *Descargar (quincenal)*:

1. La app sondea cada candidato listado en
   `src/inflacion/inegi/series_quincenal.py::QUINCENAL_HEADLINE_CANDIDATES`.
2. Clasifica cada respuesta por formato de `TIME_PERIOD` (`YYYY/MM` = mensual,
   `YYYY/MM/Q1|Q2` = quincenal).
3. Persiste los resueltos en `data/quincenal_ids_resolved.json` (sidecar
   regenerable, ignorado por git).
4. Descarga el histórico de los IDs resueltos.

Si conoces los IDs reales y prefieres fijarlos manualmente, agrégalos a
`QUINCENAL_HEADLINE_IDS` en el mismo archivo — el resolver los respeta.

## Stack

Python 3.11+ · httpx · hishel · tenacity · pydantic / pydantic-settings · pandas · NumPy · SciPy · pyarrow · Plotly · Streamlit · pytest · respx · ruff · mypy

## Licencia

MIT (declarada en [`pyproject.toml`](pyproject.toml)).

---

<div align="center">

**Autor:** Alan Vazquez, CFA ([@alanvaa06](https://github.com/alanvaa06))

</div>
