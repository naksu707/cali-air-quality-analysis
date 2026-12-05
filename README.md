# Cali Air Quality Analysis

> 🚧 **Work in progress**: this repository is under active development.

Air quality analysis for Cali, Colombia, focused on three pollutants: **NO₂, PM2.5 and O₃**.

This project is part of my master's thesis (Master's in Information Technology for Data Analytics, Universidad de San Buenaventura Cali), developed during my Queen Elizabeth Scholars research internship at Concordia University (Canada). It uses Montréal as a point of comparison.

## Related project

The Montréal side of the comparison lives in its own repository:
[montreal-air-quality-analysis](https://github.com/naksu707/montreal-air-quality-analysis)

---

## Proyecto de grado (borrador inicial)

> El documento completo está en la carpeta [`thesis/`](thesis/). Es un primer borrador y todavía no incluye referencias.

### Pregunta de investigación

*¿Qué tan expuesta está la población de Cali a niveles de contaminación del aire que representan un riesgo para la salud respiratoria y qué variables atmosféricas explican esos episodios, a partir de métodos validados con datos de Montréal?*

### Planteamiento del problema

La contaminación del aire es uno de los principales riesgos ambientales para la salud, sobre todo para niños, adultos mayores y personas con enfermedades respiratorias. En Cali, el DAGMA mide la calidad del aire y publica sus datos en el portal de datos abiertos de la Alcaldía, pero el problema no es la falta de datos, sino que todavía no se sabe qué tan expuesta está la población a niveles que superan los valores guía de la OMS.

Además, la concentración de contaminantes también depende de las condiciones atmosféricas, y por la ubicación de Cali entre cordilleras no se puede asumir que las relaciones observadas en otras ciudades se cumplan igual. Montréal, con datos más completos (9 estaciones de la RSQA, 2013–2025, ya consolidadas), sirve como referencia para desarrollar y validar los métodos que luego se entrenan con datos de Cali.

**Delimitación:** Cali; PM2.5, NO₂ y O₃; riesgo para la salud entendido como superación de los valores guía de la OMS; exposición estimada en las estaciones de monitoreo. Quedan fuera los datos clínicos, los costos económicos y las proyecciones a futuro.

### Justificación

Mientras no se sepa con qué frecuencia se superan los valores guía de la OMS ni qué condiciones atmosféricas favorecen esos episodios, ni la comunidad ni las entidades ambientales y de salud cuentan con evidencia para actuar. El trabajo es posible porque los datos ya existen y son abiertos, y usar Montréal como referencia permite probar los métodos con datos más completos antes de aplicarlos en Cali.

### Objetivos

**General:** Evaluar la exposición de la población de Cali a niveles de contaminación del aire que representan un riesgo para la salud respiratoria e identificar las variables atmosféricas que explican esos episodios, a partir de métodos validados con datos de Montréal.

**Específicos:**

1. Caracterizar las fuentes de datos de calidad del aire y de variables atmosféricas de Cali y Montréal, evaluando su cobertura, completitud y confiabilidad.
2. Diseñar una metodología para estimar la exposición a contaminantes frente a los valores guía de la OMS y modelar su relación con las variables atmosféricas, validándola con los datos de Montréal.
3. Desarrollar, con los datos de Cali, modelos que estimen la exposición de la población y determinen las variables atmosféricas que explican los episodios de contaminación.
4. Validar los modelos mediante métricas de desempeño y contrastar los resultados de exposición con los valores guía de la OMS.

---

## Data sources

| Source | Data | License |
|---|---|---|
| [DAGMA – Cali open data portal](https://datos.cali.gov.co/) | Hourly air quality and weather data by station | CC BY-SA |
| [RSQA – Ville de Montréal](https://donnees.montreal.ca/) | Air quality data used for the comparison | Open data |

## Planned structure

```
cali-air-quality-analysis/
├── data/          # Data sources and download instructions
├── notebooks/     # 01_build_daily_dataset, 02_data_review_cleaning, ...
├── reports/       # Figures and results
├── thesis/        # Master's thesis document (LaTeX, USB Cali template)
└── README.md
```

## Tech stack

Python · pandas · Jupyter Notebook · LaTeX

<div align="center">

Made by 💜 **[Maria Jose Ospina](https://github.com/naksu707)** 💜

</div>
