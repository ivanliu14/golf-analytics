# Golf Analytics

## Identificación de los factores determinantes del rendimiento y optimización del hándicap mediante análisis de datos

**Autor:** Ivan Liu Chang  
**Titulación:** Máster en Análisis de Datos Deportivos – URJC  
**Asignatura:** Programación y Análisis de Datos Deportivos

## 1. Descripción del proyecto

Este proyecto plantea el diseño de un sistema de análisis de datos deportivos aplicado al golf, cuyo objetivo es identificar los factores que influyen en el rendimiento de los jugadores y estudiar cómo pueden contribuir a la optimización del hándicap.

La propuesta contempla la recopilación, organización, limpieza y análisis de información relacionada con el rendimiento deportivo, así como la aplicación de técnicas estadísticas y modelos de análisis de datos.

Se trata de un proyecto de diseño metodológico. No se incluyen conjuntos de datos reales ni simulados, ni se presentan resultados empíricos.

## 2. Objetivos

- Identificar las variables relevantes para evaluar el rendimiento en golf.
- Definir los procedimientos necesarios para preparar y transformar los datos.
- Proponer técnicas estadísticas y modelos de análisis adecuados.
- Establecer visualizaciones que permitan interpretar los resultados.
- Diseñar una estructura de trabajo reproducible y organizada.

## 3. Estructura del proyecto

```text
golf-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── src/
│
├── reports/
│   ├── golf_analytics.qmd
│   ├── golf_analytics.html
│   └── golf_report.css
│
├── README.md
└── requirements.txt
```

## 4. Herramientas y tecnologías

- **Python:** lenguaje previsto para el tratamiento y análisis de datos.
- **Pandas y NumPy:** gestión y transformación de datos.
- **Matplotlib y Seaborn:** visualización de información.
- **Scikit-learn:** técnicas de análisis y modelización.
- **Quarto:** elaboración y renderizado del informe.
- **Git y GitHub:** control de versiones y documentación del proyecto.

## 5. Renderización del informe

Para generar el informe HTML a partir del documento Quarto, es necesario tener Quarto instalado.

Desde la carpeta raíz del proyecto, ejecutar:

```powershell
quarto render reports/golf_analytics.qmd
```

El archivo HTML generado se guardará en la carpeta `reports/`.

## 6. Repositorio GitHub

El código fuente, la documentación y el informe del proyecto están disponibles en el siguiente repositorio:

**[Golf Analytics – Repositorio GitHub](https://github.com/ivanliu14/golf-analytics)**

