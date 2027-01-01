# Golf Analytics – Caso práctico URJC

Proyecto conceptual para el Máster en Análisis de Datos Deportivos de la Universidad Rey Juan Carlos.

## Objetivo

Diseñar un flujo de análisis de datos para identificar factores asociados al rendimiento de golfistas amateurs y detectar oportunidades de mejora del hándicap.

## Decisión tecnológica

Python es el único lenguaje de programación del proyecto. Se contemplan pandas, NumPy, SciPy, matplotlib, seaborn y scikit-learn. Quarto se utiliza para documentar y generar el informe reproducible; Git/GitHub, para el control de versiones.

## Estructura

```text
golf-analytics-urjc/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
├── reports/
│   └── golf_analytics.qmd
├── logs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Requisitos

- Python 3.10 o superior.
- Quarto CLI.
- Jupyter y kernel de Python.

## Instalación

```bash
python -m venv .venv
```

En Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Renderizar el informe

Desde la carpeta raíz del proyecto:

```bash
quarto render reports/golf_analytics.qmd
```

El HTML generado se guardará en la carpeta `reports/` salvo que se configure otra ruta en Quarto.

## Nota metodológica

El informe incluye un ejemplo reproducible con datos simulados, creado únicamente para mostrar el flujo de trabajo. No son datos reales ni resultados de investigación. En una aplicación real se sustituirían por registros verificados de vueltas y se documentarían las fuentes y permisos correspondientes.

## GitHub

Después de crear el repositorio en GitHub, añadir aquí su URL definitiva y también actualizar el enlace dentro de `reports/golf_analytics.qmd`.
