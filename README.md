# evidencia

**Análisis de coyuntura con datos abiertos, paso a paso y replicables.**

Este es un repositorio general donde dejo la evidencia de lo que voy evaluando y probando para entender temas de coyuntura en Colombia. Cada carpeta responde una pregunta concreta con datos oficiales, código que cualquiera puede correr y una explicación pensada para aprender.

La idea es triple:
- **Enseñar** a usar librerías y métodos con casos reales, no con ejemplos de juguete.
- **Mostrar cómo se llega a cada cifra**, para que otras personas puedan revisarla, discutirla o mejorarla.
- **Aportar a temas de interés para todos** con análisis que no toman partido: muestran qué dicen los datos y qué no.

## Análisis disponibles

| Carpeta | Pregunta | Datos | Herramientas | Abrir |
|---|---|---|---|---|
| [`aumento_smlv_2026`](aumento_smlv_2026/) | ¿Cuántas personas ganan un salario mínimo? La tabla del DANE muestra una caída de la mitad en 2026; ¿qué pasa al corregir cómo se cuenta? | GEIH del DANE, 2025 y 2026 | Python, [`geih-analisis`](https://pypi.org/project/geih-analisis/) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnriqueForero/evidencia/blob/main/aumento_smlv_2026/cuantos_ganan_un_salario_minimo.ipynb) |

## Cómo está organizado

Un análisis = una carpeta. Así el repositorio crece sin enredarse y cada tema se puede leer, correr o citar por separado.

```
evidencia/
├── README.md                  ← propósito, índice y convenciones
├── _plantilla/                ← punto de partida para un análisis nuevo
│   ├── README.md
│   └── plantilla.ipynb
└── aumento_smlv_2026/         ← un análisis
    ├── README.md              ← la pregunta, la respuesta corta y cómo replicarla
    ├── cuantos_ganan_un_salario_minimo.ipynb
    ├── figuras/               ← gráficas en PNG
    ├── resultados/            ← tablas en Excel y metadatos de la corrida
    └── requirements.txt       ← librerías y versiones
```

## Qué tiene cada análisis
1. **Una pregunta concreta** escrita al inicio, y una respuesta corta.
2. **Datos oficiales y abiertos.** El notebook los descarga de la fuente; el repositorio no guarda datos pesados.
3. **Se corre en Google Colab con un clic**, sin instalar nada en el computador.
4. **Valida antes de concluir:** primero reproduce una cifra oficial; si no la reproduce, se detiene.
5. **Separa hechos, inferencias y vacíos**, y cita la fuente y la fecha de cada cifra.
6. **Es neutral:** explica cómo se mide y qué muestran los datos; no recomienda decisiones de política.
7. **Es pedagógico:** explica el porqué de cada paso, señala los cuidados y deja ejercicios para practicar.

## Cómo agregar un análisis
1. Copie la carpeta [`_plantilla/`](_plantilla/) y renómbrela con el tema y el año, en minúsculas y sin tildes ni espacios. Por ejemplo, `inflacion_alimentos_2027`.
2. Escriba en el README la pregunta, la respuesta corta, los datos y la forma de replicar.
3. Construya el notebook siguiendo las secciones de la plantilla.
4. Ejecútelo completo y guárdelo con las salidas, para que se pueda leer en GitHub sin correrlo.
5. Agregue una fila a la tabla de análisis de este README.

## Convenciones
- Carpetas y archivos en minúsculas, sin tildes ni espacios (`snake_case`).
- Notebooks guardados con sus salidas; los datos de entrada quedan fuera del repositorio (ver [`.gitignore`](.gitignore)).
- Cifras en formato colombiano: miles con punto y decimales con coma.
- Gráficas legibles para personas con daltonismo: cada color significa una sola cosa.
- Versión de cada librería anotada en el `requirements.txt` de la carpeta.

## Cómo citar
Forero Herrera, N. E. (2026). *evidencia: análisis de coyuntura con datos abiertos*. GitHub. https://github.com/EnriqueForero/evidencia

## Licencia
- **Código** (celdas de código de los notebooks y archivos `.py`): [MIT](LICENSE).
- **Textos, tablas y gráficas:** [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Puede copiarlos, adaptarlos y compartirlos, incluso con fines comerciales, siempre que cite la autoría y enlace este repositorio.
- **Datos:** el repositorio no redistribuye datos de terceros. Cada notebook los descarga de su fuente oficial, que fija sus propias condiciones de uso.

## Autor
Néstor Enrique Forero Herrera ([@EnriqueForero](https://github.com/EnriqueForero)), autor de la librería [`geih-analisis`](https://pypi.org/project/geih-analisis/).

Los análisis son personales, con datos públicos, y no comprometen a ninguna institución. Las correcciones y sugerencias son bienvenidas en la sección [*Issues*](https://github.com/EnriqueForero/evidencia/issues).
