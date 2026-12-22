# Documentación final: readmisión en pacientes diabéticos

Dec 22, 2026 · @Martina

## Resumen y objetivo

El proyecto analiza qué características del paciente, de la internación y del tratamiento se asocian con una readmisión en menos de 30 días.

Se trabajó sobre 99.340 internaciones de 69.987 pacientes únicos. La tasa base de readmisión temprana es de 11,4 % (11.314 internaciones).

El resultado principal es que el historial del paciente es la señal más fuerte: 8,6 % de readmisión sin internaciones previas contra 26,4 % con 3 o más. Edad y género pesan poco. Son asociaciones, no causas.

Entregables del proyecto:

| Entregable | Dónde está |
| --- | --- |
| Dashboard de Power BI | `03_powerBi/dashboard_readmision.pbix` |
| Storytelling | `04_documentacion/02_storytelling.md` |
| Video explicativo | Enlace en el README |
| Notebook de limpieza | `02_notebook/01_limpieza.ipynb` |
| Repositorio | [github.com/Martina93Fernandez/diabetes-readmision](https://github.com/Martina93Fernandez/diabetes-readmision) |

## Datos

Los datos son el conjunto [Diabetes 130-US Hospitals for years 1999-2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) del UCI Machine Learning Repository, con registros clínicos de internaciones de pacientes diabéticos en 130 hospitales de EE.UU.

| Archivo | Contenido | En el repositorio |
| --- | --- | --- |
| `diabetic_data.csv` | Una fila por internación, con datos del paciente, la estadía, el diagnóstico, la medicación y la variable `readmitted` | No (se descarga de la fuente) |
| `IDs_mapping.csv` | Equivalencias de los códigos de tipo de admisión, tipo de alta y origen de admisión | Sí, en `01_datos/raw/` |

La variable de interés es `readmitted`, que indica si el paciente volvió a internarse en menos de 30 días, después de 30 días o nunca. El proyecto usa la readmisión en menos de 30 días.

El archivo original no se sube a GitHub por su tamaño y está en el `.gitignore`.

## Limpieza y transformación

La limpieza se hizo en Python con pandas, en `02_notebook/01_limpieza.ipynb`. Estas son las decisiones principales y el motivo de cada una.

| Decisión | Qué se hizo | Por qué |
| --- | --- | --- |
| Valores faltantes | Se reemplazaron por una categoría explícita (“Sin dato”) en lugar de dejar vacíos | Para que no se pierdan filas y se vea cuánta información falta |
| Diagnósticos | Se agruparon los códigos ICD-9 en pocas categorías | Cientos de códigos son ilegibles en un filtro |
| Edad y días de internación | La edad ya venía en rangos y se limpió su formato (se quitaron los corchetes y paréntesis, por ejemplo \[70-80) pasó a 70-80), con la columna de orden age\_orden; los días se agruparon en rangos (`pd.cut`), con una columna de orden `dias_orden` | Para graficar categorías legibles y ordenadas |
| Categorías en inglés | Se tradujeron al español con un diccionario (género, raza, insulina, cambio de medicación, A1C) | Dashboard consistente en un solo idioma |
| Tablas de dimensión | Se tradujeron tipos de alta y de admisión a partir de su id | Los nombres originales eran largos y en inglés |
| Medicación | Las columnas de cada medicamento se pasaron a formato largo con `melt` y quedaron en `fact_medicacion` | Una fila por internación y medicamento facilita el análisis |
| Columnas | Se separaron las columnas necesarias para el análisis en `fact_internaciones` (35 columnas) | Un modelo más liviano |
| Exportación | CSV con codificación `utf-8-sig` | Para que Power BI muestre bien las tildes y la ñ |

El archivo original tiene 101.766 filas y 50 columnas; el análisis usa 99.340 internaciones, y en total se quitaron 24 columnas del original. El primer paso fue eliminar `weight` y `payer_code`, por tener demasiados valores faltantes (el notebook cita un 96 % de faltantes), lo que dejó 48 columnas. Las filas bajaron de 101.766 a 99.340 por dos filtros: se eliminaron 3 filas con valores no válidos en `gender` (distintos de Male y Female) y 2.423 internaciones cuyo destino al alta corresponde a pacientes fallecidos o en cuidados paliativos (ids 11, 13, 14, 19, 20 y 21), porque esos pacientes no pueden ser readmitidos y distorsionarían la tasa. Las otras 22 columnas eliminadas son las de cada medicamento (por ejemplo metformin, repaglinide, pioglitazone o tolbutamide): pasaron a `fact_medicacion` en formato largo, y la de insulina se conserva en `fact_internaciones` porque se usa en el análisis. Las 9 columnas nuevas (como `age_orden`, `dias_grupo` y `dias_orden`) completan las 35.

## Modelo de datos

El modelo en Power BI es un esquema en estrella: una tabla de hechos con las internaciones, rodeada de tablas de dimensión y de medicación. La imagen del modelo está en `assets/modelo_datos.png`.

| Tabla en Power BI | Archivo de origen | Rol | Contenido |
| --- | --- | --- | --- |
| Internaciones | `fact_internaciones.csv` | Hechos | Una fila por internación, con 35 columnas |
| Medicacion | `fact_medicacion.csv` | Hechos | Una fila por internación y medicamento (`encounter_id`, `medicamento`, `estado`) |
| TipoAdmision | `dim_tipo_admision.csv` | Dimensión | Tipo de admisión (`id`, descripción) |
| TipoAlta | `dim_tipo_alta.csv` | Dimensión | Destino al alta (`id`, descripción) |
| OrigenAdmision | `dim_origen_admision.csv` | Dimensión | Origen de la admisión (`id`, descripción) |

Todas las relaciones son de uno a muchos (1 a \*) y con filtro en una sola dirección. TipoAdmision, TipoAlta y OrigenAdmision filtran a Internaciones, e Internaciones filtra a Medicacion. Así, un filtro sobre una dimensión (por ejemplo el tipo de admisión) se propaga a los gráficos y nunca al revés. Las columnas llave (`id`, `admission_type_id`, `admission_source_id`, `discharge_disposition_id`) están ocultas para que no se usen por error en los gráficos.

Se eligió una estrella porque evita repetir descripciones largas en cada fila, mantiene los filtros predecibles y facilita revisar las relaciones, uno de los criterios de la consigna.

## Medidas y columnas DAX

Las medidas calculan los indicadores del dashboard. Se mantuvieron separadas las medidas numéricas (para gráficos y cálculos) de las medidas de texto con `FORMAT` (para mostrar cifras completas en las tarjetas, sin abreviar “99 mil”).

| Medida | Función DAX | Para qué sirve |
| --- | --- | --- |
| Total Internaciones | `COUNTROWS` | Tarjeta de contexto: 99.340 |
| Pacientes Unicos | `DISTINCTCOUNT` | Tarjeta de contexto: 69.987 |
| Readmisiones 30d | `SUM` sobre `readmitido_30` (columna de 0 y 1) | Tarjeta: 11.314 |
| % Readmisiones 30d | `DIVIDE` | Tarjeta (11,4 %) y todos los gráficos de barras |
| Promedio Dias Internacion | `AVERAGE` | Promedio de días de estadía |
| Medidas con sufijo Texto | `FORMAT` | Cifras completas con separador de miles en las tarjetas |

El promedio de medicamentos de la página Internación se calcula con el promedio del visual, sin medida propia.

Columna calculada para agrupar las urgencias previas:

```
Urgencias grupo = SWITCH(TRUE(),
    Internaciones[number_emergency] = 0, "0 urgencias",
    Internaciones[number_emergency] = 1, "1 urgencia",
    Internaciones[number_emergency] = 2, "2 urgencias",
    "3 o más")
```

Se agrupó porque las urgencias altas tenían pocos casos y mostraban porcentajes cercanos al 100 %. Esta instalación de Power BI usa la coma como separador de argumentos, no el punto y coma.

Fórmulas de las medidas:

```dax
Total Internaciones = COUNTROWS(Internaciones)

Pacientes Unicos = DISTINCTCOUNT(Internaciones[patient_nbr])

Readmisiones 30d = SUM(Internaciones[readmitido_30])

% Readmisiones 30d = DIVIDE([Readmisiones 30d], [Total Internaciones])

Promedio Dias Internacion = AVERAGE(Internaciones[time_in_hospital])

Total Internaciones Texto = FORMAT([Total Internaciones], "#,0")

Pacientes Unicos Texto = FORMAT([Pacientes Unicos], "#,0")

Readmisiones 30d Texto = FORMAT([Readmisiones 30d], "#,0")
```

## Dashboard

El dashboard tiene seis páginas de 1280 × 720 con un recorrido de lo general a lo específico.

| Página | Visuales | Mensaje |
| --- | --- | --- |
| 1. Contexto | Tarjetas, barras de internaciones previas, rosca | 11,4 % de readmisión sobre 99.340 internaciones |
| 2. Pacientes | Barras por edad, género y raza | Edad y género pesan poco |
| 3. Internación | Dispersión de días contra medicamentos, barras por días y por tipo de alta | Más días, más medicamentos; el destino al alta marca diferencias |
| 4. Tratamiento | Barras por A1C, insulina y cambio de medicación | Los ajustes de insulina se asocian con más readmisión |
| 5. Riesgo | Barras por internaciones y urgencias previas, matriz con mapa de calor | El historial previo es la señal más fuerte |
| 6. Conclusiones | Texto | Hallazgos, recomendaciones y limitaciones |

Interactividad:

- Filtros desplegables de tipo de admisión y diagnóstico principal, sincronizados en las páginas 2 a 5.
- Filtrado cruzado: al hacer clic en una barra, los demás gráficos se resaltan.
- Botones de flecha para navegar entre páginas.

Diseño: azul petróleo para cantidades, coral para la readmisión y puntos de atención, grises para el resto; títulos que enuncian el hallazgo y una línea de referencia en 11,4 %. El detalle está en el storytelling.

Herramientas: Python con pandas, Jupyter en VS Code, Power BI Desktop y Git.
