# U2A5 — Análisis Estadístico de la Encuesta EXPOTEC 2026

**ITSRLL · Análisis de Datos · Unidad 2, Actividad 5**

---

## Descripción

Este proyecto analiza las respuestas de la **Encuesta EXPOTEC 2026**, aplicada a estudiantes de preparatoria que asistieron al evento de difusión del Instituto Tecnológico Superior de la Región de los Llanos (ITSRLL).

El análisis incluye:
- Limpieza y estandarización de los datos
- Codificación numérica de variables ordinales
- Estadística descriptiva
- 9 visualizaciones (histogramas, boxplot, dispersión, correlación, barras, etc.)
- Identificación de patrones y hallazgos concretos

---

## Archivos del proyecto

```
U2A5_Analisis_EXPOTEC2026/
│
├── Encuesta EXPOTEC 2026.csv          ← Datos originales
├── U2A5.ipynb                         ← Notebook principal con todo el análisis
├── README.md                          ← Este archivo
├── U2A5_AlvarezDuran_Ruben.pdf        ← Reporte en PDF
│
└── (generados al ejecutar el notebook)
    ├── Encuesta EXPOTEC 2026 LIMPIA.csv
    ├── fig1_histogramas.png
    ├── fig2_boxplot.png
    ├── fig3_dispersion.png
    ├── fig4_correlacion.png
    ├── fig5_carreras.png
    ├── fig6_interes_universidad.png
    ├── fig7_motivos_no.png
    ├── fig8_municipios.png
    └── fig9_convencio.png
```

---

## Requisitos

- Python 3.8 o superior
- pandas
- numpy
- matplotlib
- seaborn

### Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Cómo ejecutar

### Opción A — Jupyter Notebook (local)

1. Coloca `Encuesta_EXPOTEC_2026.csv` en la misma carpeta que el notebook.
2. Abre una terminal y ejecuta:
   ```bash
   jupyter notebook U2A5_Analisis_EXPOTEC2026.ipynb
   ```
3. Ejecuta todas las celdas con **Kernel → Restart & Run All**.

### Opción B — Google Colab

1. Abre [colab.research.google.com](https://colab.research.google.com)
2. Sube el notebook: **Archivo → Subir notebook → U2A5_Analisis_EXPOTEC2026.ipynb**
3. Sube el CSV usando la celda de carga (descomenta el bloque de `files.upload()` en la celda 0)
4. Ejecuta todas las celdas con **Runtime → Run all**

---

## Estructura del análisis

| Sección | Contenido |
|---|---|
| 0 | Instalación de librerías (opcional) |
| 1 | Importar librerías y configurar estilos |
| 2 | Carga del CSV |
| 3 | Renombrado de columnas |
| 4 | Limpieza: valores nulos, texto, duplicados, etiquetas |
| 5 | Codificación numérica de variables ordinales (escala 1–4) |
| 6 | Estadísticas descriptivas |
| 7 | Visualizaciones (8 gráficas) |
| 8 | Análisis P8: pregunta de respuesta múltiple |
| 9 | Resumen automático de hallazgos |
| 10 | Exportar CSV limpio |

---

## Variables analizadas

| Nombre | Pregunta original | Tipo |
|---|---|---|
| `n_conocia` | P1 – ¿Qué tanto conocías el ITSRLL? | Ordinal → numérica |
| `n_interes` | P2 – ¿Qué tan interesado estás en estudiar aquí? | Ordinal → numérica |
| `p3_carrera` | P3 – ¿Qué carrera te interesa más? | Categórica nominal |
| `p4_tenia_decidida` | P4 – ¿Ya tenías decidida tu universidad? | Categórica nominal |
| `n_influyo` | P5 – ¿Cómo influyó la EXPOTEC en tu decisión? | Ordinal → numérica |
| `n_probabilidad` | P6 – ¿Qué tan probable que te inscribas? | Ordinal → numérica |
| `p7_opcion_universidad` | P7 – Tu opción principal de universidad es: | Categórica nominal |
| `p8_convencio` | P8 – ¿Qué te convenció del ITSRLL? (multi) | Multi-respuesta |
| `p9_motivo_no_elegir` | P9 – Si NO eligieras el ITSRLL, ¿por qué? | Categórica nominal |
| `p10_info_faltante` | P10 – ¿Qué información te falta? | Texto libre |

---

## Principales hallazgos

1. **La EXPOTEC genera interés sin importar el conocimiento previo** — La correlación entre conocimiento previo e interés posterior es r = 0.038 (casi nula).
2. **Ing. en Administración lidera la preferencia de carrera** con 103 menciones (29%), seguida de Industrias Alimentarias (79) y Mecatrónica (55).
3. **El 30% de los encuestados aún está indeciso** y representa el segmento más captable con estrategias de seguimiento.
4. **Alta correlación interés ↔ probabilidad de inscripción** (r = 0.585), confirmando que generar interés genuino es el predictor más fuerte de inscripción.

---

## Autor

**Nombre Apellido** — Número de control XXXXXXXX  
Carrera | Semestre | ITSRLL  
Guadalupe Victoria, Durango — Abril 2026
