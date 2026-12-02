# ¿Cuántas personas ganan un salario mínimo? Depende de cómo se cuente

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnriqueForero/evidencia/blob/main/aumento_smlv_2026/cuantos_ganan_un_salario_minimo.ipynb)

**La pregunta.** El 27 de noviembre de 2026, un titular de prensa nacional informó, con base en cifras del DANE, que el número de personas que ganan exactamente un salario mínimo se redujo a menos de la mitad: de 2,34 a 1,13 millones entre enero–septiembre de 2025 y el mismo periodo de 2026 (−51,6 %). ¿Qué mide esa cifra y qué pasa al revisar cómo se cuenta?

**La respuesta corta.**
- La cifra cuenta solo a quien declara un ingreso idéntico al mínimo, peso por peso. Con esa regla el número cae 51,6 %, y la réplica con los microdatos llega a las mismas cifras.
- La encuesta registra lo que la gente responde, y la gente redondea: en 2026, más personas declaran $1.750.000 que el valor exacto, $1.750.905. Además, en enero la encuesta pregunta por el salario de diciembre.
- Al reconocer esos dos rasgos, la diferencia entre los dos años es de −2,6 % y cabe dentro del margen de error de la encuesta: los datos no permiten afirmar una caída.
- Otros detalles de la medición mueven el resultado en uno u otro sentido. Con distintas reglas razonables, la variación queda entre −20 % y +15 %; ninguna se acerca a −52 %.
- El ejercicio no evalúa la política salarial ni sus efectos sobre el empleo. Muestra cómo cambia una cifra según la regla con que se cuente.

![Ocupados que ganan un salario mínimo según la regla de conteo, 2025 y 2026](figuras/1_regla_de_conteo.png)

## Qué hace el notebook, paso a paso

| Paso | Qué hace | Herramienta |
|---|---|---|
| 0 | Configura y prueba las reglas con nueve personas inventadas (prueba de humo) | — |
| 1 | Descarga 19 archivos mensuales del DANE y guarda su huella SHA-256 | `urllib`, `hashlib` |
| 2 | Une los ocho módulos de la encuesta de cada mes | `ConsolidadorGEIH` |
| 3 | Comprueba que la base reproduce el boletín del DANE de septiembre de 2026 | `IndicadoresLaborales` |
| 4 | Prepara la base de trabajo y crea las variables del ejercicio | `PreparadorGEIH` |
| 5 | Valida contra la tabla oficial de enero–octubre de 2025, celda por celda | pandas |
| 6 | Replica la cifra de enero–septiembre (−51,6 %) | pandas |
| 7–8 | Revisa dos rasgos de la medición: el redondeo y el mes de referencia | pandas |
| 9 | Calcula el resultado con las dos correcciones | pandas |
| 10 | Prueba si la diferencia supera el error de la encuesta | réplicas mensuales, linealización, `evaluar_total` |
| 11 | Revisa un tercer rasgo: el auxilio de transporte dentro del salario declarado | pandas |
| 12 | Mide qué tan sensible es el resultado a la regla de conteo | pandas |
| 13 | Reúne otras cifras para el seguimiento: ocupados, horas de trabajo y RELAB | pandas |
| — | Separa hechos, inferencias y vacíos; lista cuidados, fuentes y ejercicios para practicar | — |

## Resultados principales

| Regla de conteo | 2025 (miles) | 2026 (miles) | Variación | ¿Significativa? |
|---|---:|---:|---:|:---:|
| Valor exacto: el ingreso coincide con el mínimo, peso por peso | 2.342 | 1.133 | −51,6 % | Sí |
| Con redondeo (±$1.000) y enero contra el mínimo de diciembre | 3.024 | 2.945 | −2,6 % | No |

Ocupados que ganan un salario mínimo, promedio mensual de enero a septiembre. Con otras reglas razonables (sin enero, con otros márgenes o restando el auxilio de transporte que la persona dice haber incluido), la variación queda entre −20 % y +15 %; el paso 12 muestra cada una. Fuente: cálculos propios con los microdatos de la GEIH (DANE).

## Datos curiosos de la medición
- **En 2026, el salario más declarado por los asalariados fue $2.000.000**: 1,75 millones de personas entre febrero y septiembre, por encima de $1.750.000 (1,60 millones) y del mínimo exacto (1,22 millones). Es el mínimo más el auxilio de transporte. En 2025, el más declarado era el mínimo exacto ($1.423.500).
- **De cada 10 asalariados que reciben auxilio de transporte, 3 lo suman al salario que declaran** (2 de cada 10 en 2025).
- **En enero, la gente responde con el salario de diciembre:** en enero de 2026, ocho veces más asalariados declararon el mínimo anterior que el nuevo.

![Asalariados por salario declarado frente al mínimo, 2025 y 2026](figuras/3_salario_2000000_auxilio.png)

## Qué va a aprender
- Dónde están los microdatos de la GEIH y cómo descargarlos de forma verificable.
- Cómo unir los módulos de la encuesta y preparar una base con [`geih-analisis`](https://pypi.org/project/geih-analisis/).
- Por qué el factor de expansión convierte una muestra en cifras del país.
- Cómo validar una réplica contra cifras oficiales antes de concluir.
- Cómo una regla de conteo puede producir una caída que no ocurrió.
- Cómo probar si una diferencia entre dos años es mayor que el error de la encuesta.
- Cómo separar lo que muestran los datos de lo que se infiere y de lo que falta saber.

## Cómo replicarlo

**En Google Colab (recomendado).** Abra el notebook con el botón de arriba y elija *Entorno de ejecución → Ejecutar todo*. La primera vez descarga 1,2 GB del DANE y tarda entre 30 y 45 minutos. Si guarda los datos en Google Drive (el paso 0 explica cómo), las siguientes corridas tardan 2 o 3 minutos.

**En su computador**, con Python 3.9 o superior:

```bash
pip install -r requirements.txt
jupyter lab cuantos_ganan_un_salario_minimo.ipynb
```

**Si prefiere bajar los datos a mano**, están en el catálogo de microdatos del DANE: [2025 (catálogo 853)](https://microdatos.dane.gov.co/index.php/catalog/853/get-microdata) y [2026 (catálogo 900)](https://microdatos.dane.gov.co/index.php/catalog/900/get-microdata). Guarde los ZIP mensuales, con su nombre original, en `geih_salario_minimo/zip_dane/` y ejecute el notebook: reconocerá los archivos que ya están.

## Cuidados al leer los resultados
- Nada en el notebook mide el efecto del salario mínimo sobre el empleo: compara cómo se cuenta, no qué causó qué.
- El ingreso es autodeclarado. Ninguna regla separa con certeza a quien redondea de quien de verdad gana un poco menos.
- La magnitud y hasta la dirección del cambio dependen de la regla de conteo; por eso el notebook reporta el rango.
- El error de muestreo es aproximado: los microdatos públicos no traen el estrato ni el segmento del diseño.
- La cifra de enero–septiembre de 2026 no está publicada en el sitio del DANE; viene de la prensa. La validación celda por celda se hizo contra la tabla oficial de enero–octubre de 2025.
- Otras cifras apuntan en direcciones distintas y vale la pena seguirlas: la GEIH registra 526 mil ocupados más que en 2025, mientras que en el RELAB las relaciones laborales dependientes cayeron frente a 2025 en julio y agosto, y en la GEIH aumentaron los ocupados que trabajan menos de 40 horas. Con estos datos no se pueden atribuir a una causa en particular.

## Archivos de esta carpeta

| Archivo | Qué contiene |
|---|---|
| [`cuantos_ganan_un_salario_minimo.ipynb`](cuantos_ganan_un_salario_minimo.ipynb) | El notebook, ejecutado y con todas sus salidas |
| [`figuras/`](figuras/) | Las cuatro gráficas en PNG |
| [`resultados/resultados_salario_minimo.xlsx`](resultados/resultados_salario_minimo.xlsx) | Las tablas del análisis, una por hoja |
| [`resultados/metadatos_corrida.json`](resultados/metadatos_corrida.json) | Parámetros de la corrida y huellas SHA-256 de los archivos del DANE |
| [`requirements.txt`](requirements.txt) | Librerías y versiones |

## Fuentes
Consultadas entre el 30 de noviembre y el 2 de diciembre de 2026.
- DANE, microdatos de la GEIH: [catálogo 853 (2025)](https://microdatos.dane.gov.co/index.php/catalog/853) y [catálogo 900 (2026)](https://microdatos.dane.gov.co/index.php/catalog/900), con cuestionario, diccionario de variables y metodología.
- DANE, [Información de contexto para la mesa de concertación del salario mínimo 2026](https://www.dane.gov.co/files/operaciones/GEIH/press-GEIH-Insumos%20contextoMesaConcertacion-2026.pdf) (diciembre de 2025).
- DANE, [Boletín técnico de la GEIH, septiembre de 2026](https://www.dane.gov.co/files/operaciones/GEIH/bol-GEIH-sep2026.pdf).
- DANE, RELAB: [julio de 2026](https://www.dane.gov.co/files/operaciones/RELAB/pres-RELAB-jul2026.pdf) y [agosto de 2026](https://www.dane.gov.co/files/operaciones/RELAB/pres-RELAB-ago2026.pdf).
- Decretos 1572 y 1573 de 2024 (mínimo y auxilio de 2025); Decretos 1469 y 1470 de 2025 (mínimo y auxilio de 2026).
- UGPP, [ABC de seguridad social](https://www.ugpp.gov.co/wp-content/uploads/2026/07/ABC-de-seguridad-social-para-conductores-de-taxi-Disenado-Acessible.pdf): el auxilio de transporte no hace parte del ingreso base de cotización.
- Banco de la República, *Ensayos sobre Política Económica* n.º 103 (2022), [doi.org/10.32468/espe103](https://doi.org/10.32468/espe103).
- Wolter, K. M. (2007), *Introduction to Variance Estimation*, 2.ª ed., Springer.

## Cómo citar
Forero Herrera, N. E. (2026). *¿Cuántas personas ganan un salario mínimo? Depende de cómo se cuente*. Repositorio evidencia, GitHub. https://github.com/EnriqueForero/evidencia/tree/main/aumento_smlv_2026

**Licencia:** código con licencia [MIT](../LICENSE); textos, tablas y gráficas con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).

Análisis personal con datos públicos; no compromete a ninguna institución. Si encuentra un error o tiene una sugerencia, abra un *issue* en el repositorio.
