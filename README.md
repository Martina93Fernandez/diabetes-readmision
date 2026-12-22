# Readmisión en pacientes diabéticos: análisis y dashboard en Power BI

Proyecto final del Desafío Profesional Data Analyst (Digital House). Analiza qué características del paciente, de la internación y del tratamiento se asocian con una readmisión en menos de 30 días.

## Pregunta de análisis

¿Qué características del paciente, de la internación y del tratamiento se asocian con volver a internarse dentro de los 30 días?

Son asociaciones observadas en los datos, no relaciones de causa y efecto.

## Datos

- Fuente: [Diabetes 130-US Hospitals for years 1999-2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (UCI Machine Learning Repository).
- 99.340 internaciones en 130 hospitales de EE.UU., con 69.987 pacientes únicos.
- Tasa base de readmisión temprana: 11,4 % (11.314 internaciones).
- El archivo original `diabetic_data.csv` no está en el repositorio por su tamaño. Para reproducir el análisis, descargalo desde el enlace anterior y guardalo en `01_datos/raw/`.

## Herramientas

- **Python (pandas)** en Jupyter / VS Code: limpieza y transformación de los datos.
- **Power BI Desktop**: modelo de datos, medidas DAX y dashboard interactivo.

## Hallazgos principales

- El historial del paciente es la señal más fuerte: 8,6 % de readmisión sin internaciones previas contra 26,4 % con 3 o más.
- Las urgencias previas siguen el mismo patrón: de 10,7 % (ninguna) a 25,3 % (3 o más).
- El destino al alta marca diferencias grandes: 9,3 % a domicilio contra 27,7 % con traslado a rehabilitación.
- Edad (9,8 % a 12,6 %) y género (11,5 % mujeres, 11,3 % hombres) pesan poco.
- Los pacientes con cambios de dosis de insulina muestran más readmisión (14,2 % y 13,3 %) que los de dosis estable (11,4 %).

El detalle completo está en [`04_documentacion/02_storytelling.md`](04_documentacion/02_storytelling.md).
Documentación completa: [04_documentacion/03_documentacion_final.md](04_documentacion/03_documentacion_final.md)

## Estructura del proyecto

```
01_datos/
    raw/            datos originales (IDs_mapping.csv; el CSV principal se descarga aparte)
    procesados/     tablas limpias para Power BI
02_notebook/        notebook de limpieza (01_limpieza.ipynb)
03_powerBi/         dashboard (dashboard_readmision.pbix)
04_documentacion/   storytelling y documentación
05_video/           video explicativo
assets/             imágenes
```

## Modelo de datos

Modelo en estrella con una tabla de hechos de internaciones (`fact_internaciones`), una tabla de medicación (`fact_medicacion`) y dimensiones de tipo de admisión, tipo de alta y origen de admisión, con relaciones uno a muchos.

## Dashboard

Seis páginas: Contexto, Pacientes, Internación, Tratamiento, Riesgo y Conclusiones. Incluye filtros desplegables de tipo de admisión y diagnóstico principal sincronizados entre páginas, filtrado cruzado entre gráficos y botones de navegación.

## Video explicativo

[Ver el video de 5 minutos](https://1drv.ms/v/c/addfc0839c053abf/IQArkpXMiZ8FT7GuRa3YAyACAflkB8NVtw-RnmkA7t2xS2E?e=BQ5MAu)

## Limitaciones

- Datos de 1999 a 2008; las prácticas actuales pueden diferir.
- Un mismo paciente puede aparecer en varias internaciones.
- Hay grupos con pocos casos cuyos porcentajes son inestables.
- No están disponibles variables como la gravedad de la enfermedad o la adherencia al tratamiento.

## Autora

Martina Fernandez · [GitHub](https://github.com/Martina93Fernandez)
