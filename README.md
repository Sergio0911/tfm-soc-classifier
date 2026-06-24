# Sistema Inteligente de Apoyo a la Detección de Incidentes de Ciberseguridad en un SOC

**Autor:** Sergio Luis Andino Dávalos  
**Directora:** María Teresa García Ordás  
**Maestría en Inteligencia Artificial — Universidad Internacional de La Rioja (UNIR)**  
**Fecha:** Julio 2026

---

## Descripción

Este repositorio contiene el código fuente, el dataset anonimizado y la documentación del experimento desarrollado para el Trabajo de Fin de Máster (TFM) titulado *"Sistema inteligente de apoyo a la detección de incidentes de ciberseguridad en un SOC"*.

El trabajo propone y evalúa un sistema de clasificación binaria supervisada de eventos de seguridad —relevante / no relevante— sobre datos reales exportados del SIEM de un SOC empresarial en Paraguay. El objetivo es asistir al analista en la priorización de alertas, reduciendo el impacto de la fatiga de alertas sin reemplazar el juicio humano.

Se implementaron dos modelos: **Random Forest** (algoritmo principal) y **XGBoost** (modelo comparativo), evaluados sobre un corpus de 2.000 eventos distribuidos en cuatro casos de uso operacionales.

---

## Estructura del repositorio

```
soc-classifier/
├── README.md
├── requirements.txt
├── data/
│   └── dataset_anonimizado.csv       # 2.000 eventos anonimizados, 13 variables
├── models/
│   ├── modelo_rf_exp2.pkl            # Random Forest — Experimento 2 (modelo principal)
│   └── modelo_xgb_exp2.pkl           # XGBoost — Experimento 2 (modelo comparativo)
└── notebooks/
    └── TFM_Clasificacion_SOC_v2.ipynb  # Pipeline completo reproducible
```

---

## Dataset

El archivo `data/dataset_anonimizado.csv` contiene 2.000 eventos de seguridad distribuidos en cuatro casos de uso:

| Caso de uso | Descripción | Eventos |
|---|---|---|
| UC01 | Brute Force Active Directory | 500 |
| UC02 | Escaneos de red | 500 |
| UC03 | Repeated Attacks Against Host | 500 |
| UC04 | WAF Attacks | 500 |

**Distribución de clases:** 1.557 no relevantes (77,8%) / 443 relevantes (22,2%)

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| `NormalMsgDate` | datetime | Timestamp del evento |
| `NormalMsgDateLower` | datetime | Límite inferior de la ventana de correlación |
| `NormalMsgDateUpper` | datetime | Límite superior de la ventana de correlación |
| `Login` | string | Usuario anonimizado (usuario_001 … usuario_188) |
| `src_ip` | string | IP de origen anonimizada (rangos RFC 5737 para externas) |
| `dst_ip` | string | IP de destino anonimizada |
| `dst_hostname` | string | Hostname de destino anonimizado |
| `EntityID` | int | Identificador de entidad cliente (sin cambios) |
| `FactCount` | int | Conteo de ocurrencias en la ventana de correlación |
| `MsgCount` | int | Conteo de mensajes asociados |
| `DateEdited` | datetime | Timestamp de edición anonimizado |
| `caso_uso` | string | Caso de uso (UC01–UC04) |
| `etiqueta` | int | Etiqueta binaria: 1 = relevante, 0 = no relevante |

**Nota sobre anonimización:** Los nombres de usuario, direcciones IP y hostnames han sido reemplazados por identificadores genéricos manteniendo la coherencia interna (el mismo valor real siempre recibe el mismo identificador). Los timestamps fueron desplazados en un offset fijo preservando la estructura temporal relativa. Los identificadores internos del SIEM fueron eliminados.

---

## Experimentos

El notebook implementa dos experimentos:

**Experimento 1** — Conjunto completo de variables (incluyendo `FactCount`). Produce métricas perfectas (AUC-ROC = 1,0) por circularidad metodológica: el criterio de etiquetado utilizó `FactCount` como variable de decisión principal. Documentado con fines de transparencia metodológica.

**Experimento 2** — Variables contextuales únicamente (sin `FactCount`, `MsgCount` ni `intensidad`). Es el experimento principal del TFM. Evalúa la capacidad real de generalización de los modelos a partir de variables de red, identidad y temporalidad.

### Resultados principales (Experimento 2 — Segunda iteración, 2.000 eventos)

| Modelo | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|---|---|---|---|---|---|
| Random Forest | 0,8450 | 0,6311 | 0,7303 | 0,6771 | 0,8974 |
| XGBoost | 0,8575 | 0,6569 | 0,7528 | 0,7016 | 0,9079 |

---

## Reproducibilidad

### Requisitos

```bash
pip install -r requirements.txt
```

### Ejecutar el pipeline completo

1. Colocar `dataset_anonimizado.csv` en la carpeta `data/`
2. Abrir `notebooks/TFM_Clasificacion_SOC_v2.ipynb`
3. Ejecutar todas las celdas en orden

El notebook lee el dataset, realiza el preprocesamiento, entrena ambos modelos con grid search y validación cruzada, genera las figuras y guarda los modelos `.pkl` en la carpeta `models/`.

**Semilla aleatoria:** `random_state=42` en todas las operaciones estocásticas.

### Cargar los modelos entrenados

```python
import pickle

with open('models/modelo_rf_exp2.pkl', 'rb') as f:
    rf_model = pickle.load(f)

with open('models/modelo_xgb_exp2.pkl', 'rb') as f:
    xgb_model = pickle.load(f)
```

---

## Nota sobre confidencialidad

El dataset original fue exportado del SIEM de un SOC empresarial en producción en Paraguay. Por razones de confidencialidad operacional, el dataset publicado en este repositorio es una versión anonimizada que no contiene información identificable de clientes, usuarios, infraestructura ni patrones de ataque reales. El dataset anonimizado es funcionalmente equivalente al original para fines de reproducibilidad del experimento.
