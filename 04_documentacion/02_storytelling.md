# Storytelling: readmisión en pacientes diabéticos

16 de diciembre de 2026 · Martina

## Contexto y pregunta

El dashboard analiza 99.340 internaciones de pacientes diabéticos en 130 hospitales de EE.UU. entre 1999 y 2008 (UCI Diabetes 130-US Hospitals) y busca qué características se asocian con una readmisión en menos de 30 días.

La pregunta central: 
¿Qué características del paciente, de la internación y del tratamiento se asocian con volver a internarse dentro de los 30 días?

Punto de partida: 11.314 de las 99.340 internaciones terminaron en readmisión temprana, una tasa base de 11,4 %. Cada gráfico se lee contra esa referencia.

Son asociaciones observadas en los datos, no relaciones de causa y efecto.

## La historia página por página

El recorrido va de lo general a lo específico: primero el contexto, después quién es el paciente, cómo fue la internación y qué tratamiento recibió, y por último dónde se concentra el riesgo.

| Página | Pregunta que responde | Mensaje principal |
| --- | --- | --- |
| 1. Contexto | ¿De qué tamaño es el problema? | 99.340 internaciones, 69.987 pacientes únicos, 11.314 readmisiones: 11,4 % |
| 2. Pacientes | ¿Quién se readmite? | La edad pesa poco (9,8 % a 12,6 %); el género casi nada (11,5 % mujeres, 11,3 % hombres) |
| 3. Internación | ¿Cómo fue la estadía? | Más días, más medicamentos (11,1 el día 1, 25,5 el día 14); el destino al alta marca diferencias grandes |
| 4. Tratamiento | ¿Qué se hizo durante la internación? | Cambiar o ajustar la insulina se asocia con más readmisión; la A1C no medida también |
| 5. Riesgo | ¿Dónde se concentra? | El historial previo del paciente es la señal más fuerte |
| 6. Conclusiones | ¿Qué hacemos con esto? | Hallazgos, recomendaciones y cuidados de interpretación |

Los filtros de tipo de admisión y diagnóstico principal están sincronizados en las páginas 2 a 5, y las flechas permiten recorrer la historia en orden. Al hacer clic en una barra, el resto de los gráficos se resalta y muestra cómo cambia el panorama para ese grupo.

## Hallazgos clave con los números verificados

La señal más fuerte es el historial del paciente: a más internaciones previas y más urgencias, más readmisión. Edad y género pesan poco.

| Factor | Grupo | % readmisión (referencia 11,4 %) |
| --- | --- | --- |
| Internaciones previas | 0 | 8,6 % |
| Internaciones previas | 3 o más | 26,4 % |
| Urgencias previas | 0 | 10,7 % |
| Urgencias previas | 3 o más | 25,3 % |
| Destino al alta | A domicilio | 9,3 % |
| Destino al alta | Traslado a rehabilitación | 27,7 % |
| Insulina | No recibió | 10,2 % |
| Insulina | Bajó la dosis | 14,2 % |
| Cambio de medicación | Sin cambio / Con cambio | 10,8 % / 12,0 % |
| Prueba A1C | Normal / No medida | 9,8 % / 11,7 % |
| Edad | Rango entre grupos | 9,8 % a 12,6 % |
| Género | Mujeres / hombres | 11,5 % / 11,3 % |

- **Acumulación de riesgo:** en la matriz edad × internaciones previas, con 2 o más previas el riesgo supera el 15 % a casi cualquier edad; el máximo llega a 41,7 %.
- **Duración:** el porcentaje sube de 9,9 % (1 a 3 días) a 13,9 % (7 a 9 días) y baja a 13,3 % en estadías más largas.
- **Carga de tratamiento:** el promedio de medicamentos pasa de 11,1 el día 1 a 25,5 el día 14.

## Recomendaciones

La recomendación central es concentrar el seguimiento en los pacientes con historial de internaciones y urgencias, en lugar de repartirlo por edad o género.

1. **Priorizar el seguimiento post-alta** de pacientes con 2 o más internaciones previas o 2 o más urgencias: su riesgo ronda el 18 % o más, contra 8,6 % de quienes no tienen internaciones previas.
2. **Reforzar el plan de alta en traslados a rehabilitación y a otros tipos de internación**, que muestran 27,7 % y 20,9 % de readmisión.
3. **Revisar la gestión de la insulina durante la internación**: los grupos con ajuste de dosis (14,2 % y 13,3 %) superan al de dosis estable (11,4 %). Sirve para investigar el protocolo, no para concluir que el ajuste causa la readmisión.
4. **Medir la A1C en todos los pacientes**: el grupo sin medición tiene 11,7 %, por encima del grupo con resultado normal (9,8 %).
5. **No segmentar por género**: la diferencia es de 0,2 puntos.

## Limitaciones y cuidado con la interpretación

Todo lo que muestra el dashboard son asociaciones; no prueban que un factor provoque la readmisión.

- **Datos antiguos:** son internaciones de 1999 a 2008 en hospitales de EE.UU.; las prácticas actuales pueden diferir.
- **Un paciente, varias internaciones:** hay 99.340 internaciones de 69.987 pacientes únicos, así que algunos pacientes cuentan más de una vez.
- **Grupos chicos:** en la matriz, las celdas extremas (0 a 10 y 90 a 100 años, 3 o más previas) tienen pocos casos y sus porcentajes son inestables. En el gráfico de destino al alta se muestran solo los grupos con al menos 1.000 pacientes.
- **Valores sin dato:** categorías como "Sin dato" o A1C no medida reflejan información faltante, no necesariamente un perfil clínico.
- **Variables omitidas:** gravedad de la enfermedad, adherencia y condiciones sociales no están en los datos y pueden explicar parte de las diferencias.

## Decisiones de diseño: colores, jerarquía, interactividad

El diseño busca que cada página se entienda en pocos segundos y que el color tenga un significado fijo.

- **Color:** azul petróleo para cantidades, coral para la readmisión y los puntos de atención, grises para el resto. El mapa de calor va de gris claro a coral.
- **Títulos que dicen el hallazgo:** cada gráfico declara su conclusión (por ejemplo, "Con 2 o más internaciones previas, el riesgo supera el 15 % a casi cualquier edad").
- **Línea de referencia:** una línea punteada en 11,4 % permite comparar cada barra con la tasa base.
- **Formato consistente:** página de 1280 × 720, márgenes de 24 px, separación de 16 px, porcentajes con formato "11,4 %" y categorías traducidas al español.
- **Variedad de gráficos:** barras, dispersión, rosca y matriz con mapa de calor, cada uno elegido según la pregunta.
- **Interactividad:** filtros desplegables de tipo de admisión y diagnóstico principal sincronizados entre páginas, filtrado cruzado entre gráficos y botones de navegación con flechas.
- **Diagnóstico agrupado** según los criterios ICD-9 de Strack et al. (2014) para reducir cientos de códigos a pocas categorías legibles.
