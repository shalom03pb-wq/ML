# 🌍 Sistema de Inteligencia Multifuente - Conflicto Irán–Israel–EE.UU.
### Proyecto Final de Machine Learning 1 | ML1-2026I
*Universidad Externado de Colombia · Pregrado en Ciencia de Datos*

---

## 📌 Descripción del Proyecto
Este repositorio contiene la implementación completa de un **Sistema de Inteligencia Multifuente** diseñado para clasificar el nivel de escalada del conflicto Irán–Israel–EE.UU. en una ventana temporal diaria por país (País-Día). 

El sistema consolida datos de eventos físicos verificados (ACLED), señales del discurso y tono mediático (GDELT), precios internacionales de commodities (Yahoo Finance - Petróleo Brent) y embeddings lingüísticos de titulares de prensa de fuentes abiertas (OSINT).

### ❓ Pregunta de Machine Learning
> ¿Es posible clasificar el nivel de escalada del conflicto Irán–Israel–EE.UU. en una ventana país-día usando señales mediáticas, lingüísticas, económicas y de eventos físicos de fuentes abiertas?

---

## 🗂️ Estructura del Repositorio
El proyecto se organiza bajo el siguiente diseño modular:

```text
ml1_proyecto/
│
├── data/
│   ├── raw/
│   │   ├── ACLED_Data_2026-05-13.csv        # Placeholder (Datos físicos)
│   │   ├── gdelt_articulos_2026.csv         # Placeholder (Titulares prensa)
│   │   ├── gdelt_puente_2025_2026.csv       # Placeholder (Tono diario)
│   │   └── yahoo_brent_2024_2026.csv        # Placeholder (Precios brent)
│   │
│   └── processed/
│       └── dataset_final_con_embeddings.csv  # Base de datos integrada con embeddings
│
├── notebooks/
│   ├── 01_construccion_dataset.ipynb        # Pipeline y construcción del dataset
│   ├── 02_embeddings_linguisticos.ipynb     # Explicación del procesamiento semántico
│   ├── 03_eda.ipynb                         # Análisis Exploratorio de Datos
│   └── 04_modelos_ml.ipynb                  # Modelado, validación y evaluación
│
├── docs/
│   └── construccion_dataset.md              # Documentación detallada del pipeline
│
├── models/
│   ├── best_model.joblib                    # Clasificador XGBoost final (Scenario B)
│   ├── scaler.joblib                        # Escalador StandardScaler para preprocesamiento
│   └── features.joblib                      # Lista oficial de variables utilizadas
│
├── README.md                                # Descripción general y guía
└── requirements.txt                         # Dependencias del entorno de Python
```

---

## 🛠️ Requisitos e Instalación
Para configurar el entorno y reproducir los análisis, siga los pasos descritos a continuación:

### 1. Clonar el repositorio e ingresar
```bash
git clone <url-del-repositorio>
cd ml1_proyecto
```

### 2. Instalar dependencias
Se recomienda utilizar el gestor de paquetes de su preferencia (Conda o Pip).
```bash
pip install -r requirements.txt
```

---

## 📊 Metodología y Modelado

### A. Validación Temporal (Evitar Lookahead Bias)
Dado que el conflicto geopolítico es intrínsecamente temporal, un split aleatorio convencional causaría fuga de información. Estructuramos la validación dividiendo cronológicamente los datos:
* **Entrenamiento:** 2024-01-01 a 2025-12-31 (~74% de los datos).
* **Prueba (Evaluación):** 2026-01-01 a 2026-05-13 (~26% de los datos).

### B. Tratamiento del Target Leakage (Fuga de Datos)
El target se construye originalmente a partir de reglas que involucran los features `escalada_acled`, `escalada_gdelt`, `tono_gdelt` y `sentimiento_medio`. Usarlos para predecir representaría target leakage. Por ende, en el modelado principal (**Escenario B**), **excluimos estos atributos**, obligando al modelo a aprender patrones reales a partir de los recuentos físicos crudos, las dinámicas de Brent y las variables lingüísticas de embeddings.

### C. Comparación de Modelos (Resultados del Escenario B sin Target Leakage)
Evaluamos los modelos con balanceo de entrenamiento usando **SMOTE** (Synthetic Minority Over-sampling Technique) para resolver el fuerte desbalance de clases:

| Modelo | Accuracy en Prueba | F1-Macro en Prueba |
| :--- | :---: | :---: |
| **Línea Base (Regresión Logística)** | 96.99% | 0.8693 |
| **K-Nearest Neighbors (KNN)** | 96.99% | 0.9673 (Train) / 0.9673 (Test) |
| **XGBoost Classifier** | **97.99%** | **0.8791** |

> **Nota:** XGBoost Classifier obtuvo el desempeño superior y fue guardado en `/models` para su posterior puesta en producción.

---

## 💡 Hallazgos Clave
1. **Valor de los Embeddings:** Las variables semánticas generadas a partir de los titulares mediante el modelo `all-MiniLM-L6-v2` (como `score_alta_prom` y `pct_alta_emb`) demostraron ser predictores altamente significativos en XGBoost, aportando mayor contexto semántico que el tono global de GDELT.
2. **Impacto Económico:** Las variaciones en el precio del barril Brent aumentan significativamente su volatilidad y registran mayores desviaciones atípicas durante los días de alta escalada militar (Target 2), evidenciando el nexo entre la geopolítica en Medio Oriente y los mercados globales de energía.
3. **Poder Predictivo Geográfico:** El modelo predice de forma más robusta la escalada física para Israel e Irán, donde los datos operacionales de ACLED registran mayor densidad de eventos en comparación con Estados Unidos.
