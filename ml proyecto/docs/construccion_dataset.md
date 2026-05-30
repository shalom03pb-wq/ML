# Construcción del Dataset y Pipeline de Integración

Este documento detalla la metodología de ingeniería de datos utilizada para consolidar el **Sistema de Inteligencia Multifuente del Conflicto Irán–Israel–EE.UU.** en una granularidad de **País-Día**.

---

## 1. Unidad de Análisis y Parámetros
* **Unidad de Análisis:** País-Día. Cada registro del dataset corresponde a un país específico en una fecha determinada.
* **Países (3):** Irán, Israel, Estados Unidos.
* **Período Temporal:** 2024-01-01 a 2026-05-13 (864 días consecutivos).
* **Total de Filas:** 2,592 (864 días × 3 países).
* **Total de Columnas:** 41.

---

## 2. Origen de Datos y Procesamiento
El dataset consolidado integra señales de tres dimensiones operacionales:

### A. Dimensión Física: ACLED (Armed Conflict Location & Event Data)
* **Objetivo:** Capturar la violencia física ocurrida directamente en el terreno.
* **Origen:** 29,811 eventos registrados entre enero 2024 y mayo 2025.
* **Agregaciones por País-Día:**
  * `n_eventos`: Total de eventos violentos registrados en el día.
  * `n_batallas`: Frecuencia de combates directos.
  * `n_explosiones`: Violencia a distancia (bombardeos, ataques con misiles y drones).
  * `n_protestas`: Frecuencia de disturbios o manifestaciones.
  * `total_bajas`: Conteo acumulado de muertes reportadas.
  * `pob_afectada_1km`: Suma de población civil expuesta a menos de 1 km de los eventos.
  * `escalada_acled`: Discretización de severidad (0: Calma, 1: Media, 2: Ataques severos).

### B. Dimensión Mediática: GDELT Project
* **Objetivo:** Analizar la cobertura global de noticias y el tono editorial asociado a cada país.
* **Métricas directas:**
  * `tono_gdelt`: Tono promedio diario del discurso (rango normal de -10 a +10).
  * `escalada_gdelt`: Tono clasificado en tres niveles (2 si tono < -5, 1 si tono < -2, 0 si tono ≥ -2).
  * `n_articulos_2026`: Volumen de artículos en el año 2026.
  * `n_fuentes_2026`: Diversidad de medios informando sobre el país.
  * `sentimiento_medio`: Intensidad del tono de noticias en 2026.

### C. Dimensión Económica: Yahoo Finance
* **Objetivo:** Capturar la señal macroeconómica ante tensiones globales.
* **Variable:** Precios del petróleo crudo Brent (595 días bursátiles).
* **Procesamiento:** Los precios y retornos del Brent se interpolan y replican para los 3 países el mismo día, reflejando el impacto global.
  * `precio_brent`: Precio de cierre del barril de Brent en dólares.
  * `brent_variacion`: Retorno porcentual diario del precio del barril.
  * `brent_7d`: Variación porcentual acumulada a 7 días.

---

## 3. Lógica de Construcción del Target (Prioridad)
La variable objetivo `target` discretiza el nivel de escalada geopolítica en tres niveles:
* **0 (Baja Escalada):** Días tranquilos, de-escalación o diplomacia.
* **1 (Media Escalada):** Tensión activa, despliegues, amenazas o protestas menores.
* **2 (Alta Escalada):** Ataques físicos de gran escala, bombardeos o declaraciones críticas.

Se implementa una cascada de prioridad lógica para evitar sesgos informativos y priorizar los hechos físicos sobre los discursos:

1. **Prioridad 1 (ACLED - Hechos Físicos):** Si `escalada_acled` es 2 (Alta) o 1 (Media), se hereda ese valor directamente.
2. **Prioridad 2 (GDELT - Tono Mediático):** En ausencia de eventos físicos o posterior a mayo de 2025, si `tono_gdelt` < -5, el target es 2. Si `tono_gdelt` < -2, el target es 1.
3. **Prioridad 3 (Noticias 2026 - Sentimiento Lingüístico):** Si `sentimiento_medio` ≥ 4, el target es 2. Si `sentimiento_medio` ≥ 2, el target es 1.
4. **Defecto:** Si ninguna condición se cumple, se asigna 0.

---

## 4. Análisis Semántico con Embeddings (Titulares GDELT)
El pipeline lingüístico traduce 685 títulos noticiosos de 2026 a vectores densos mediante el modelo de lenguaje de alto desempeño `all-MiniLM-L6-v2`.

### Lógica de Comparación
Se establecieron frases de referencia para cada categoría (p. ej., *"Israel conducts massive airstrike bombing Iran"* para Alta y *"Iran and US resume diplomatic negotiations"* para Baja). Cada titular se compara contra los tres conjuntos mediante **similitud coseno**. La categoría con mayor promedio de similitud clasifica el titular.

### Variables Generadas
A nivel diario, los resultados se agregan en 9 variables:
* `nivel_emb_dia`: Clasificación modal (dominante) de las noticias del día (0, 1, 2).
* `pct_alta_emb`, `pct_media_emb`, `pct_baja_emb`: Proporción de titulares clasificados en cada categoría en el día.
* `score_alta_prom`, `score_media_prom`, `score_baja_prom`: Similitud coseno promedio del día contra las plantillas.
* `confianza_prom`: Diferencia entre la similitud del mejor score y el segundo mejor (certeza del modelo).
* `n_titulares`: Cantidad total de titulares del día.

---

## 5. Decisiones Metodológicas Clave y Límites

> [!WARNING]
> **Advertencia de Target Leakage (Fuga de Datos):**
> Al analizar las reglas de construcción de la variable objetivo, descubrimos que los features `escalada_acled`, `escalada_gdelt`, `tono_gdelt` y `sentimiento_medio` determinan matemáticamente el target. Utilizarlos como predictores representa un sobreajuste artificial (leakage).
>
> Para el desarrollo de machine learning riguroso en el Notebook 4, implementamos dos esquemas de modelado:
> * **Escenario A (Con fuga):** Logra ~98% de F1-Macro pero es inútil operacionalmente porque solo memoriza las reglas de etiquetado.
> * **Escenario B (Sin fuga - Real):** Excluye las variables condicionales y obliga al modelo a clasificar la escalada basándose en las señales crudas (conteo de eventos físicos de ACLED, variaciones económicas del precio Brent y variables lingüísticas agregadas de embeddings). Este modelo logra un robusto **0.8791** de F1-Macro (XGBoost).

### Limitaciones del Sistema
1. **Desbalance Geográfico en ACLED:** ACLED solo reporta eventos en el territorio operativo del conflicto (Medio Oriente), por lo que la actividad física directa para Estados Unidos es prácticamente nula, forzando a depender de señales mediáticas para dicho actor.
2. **Desconexión Temporal:** ACLED tiene registros validados únicamente hasta mayo de 2025. El período posterior (2025-2026) depende fuertemente de la aproximación mediática de GDELT.
3. **Idioma:** GDELT tiene un sesgo hacia publicaciones en inglés. La cobertura local en hebreo o persa puede estar subrepresentada.
