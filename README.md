# Predicción multiclase de riesgo cardiovascular

Práctica 1 de Machine Learning - Máster en Inteligencia Artificial (UMU) - Curso 2026/2027

## Descripción

Se predice el riesgo cardiovascular de un paciente en tres clases (0 Bajo, 1 Moderado, 2 Alto) a partir de 27 variables clínicas y de hábitos de vida de 2254 pacientes.

El trabajo se divide en dos notebooks:

- **Análisis exploratorio:** Valores ausentes, valores imposibles, atípicos, desbalanceo de clases, correlaciones e incoherencias entre variables.

- **Modelado**: Se reserva un 20% estratificado como test y se usa validación cruzada estratificada de 5 pliegues. El preprocesado incluye la corrección de valores imposibles, la imputación (mediana o KNN), el escalado robusto y la codificación de las varibales categóricas. El desbalanceo se trata con pesos de clase o con SMOTE. 
Finalmente se comparan cinco modelos:
    - Regresión logística
    - Árbol de decisión
    - Random Forest
    - HistGradientBoosting
    - AdaBoost

Cada modelo se evalúa en las cuatro variantes de preprocesado, con ajuste de hiperparámetros mediante `RandomizedSearchCV`. Las métricas son el F1 macro (usado para la selección), el recall de riesgo alto (métrica clínica de importancia) y la balanced accuracy.

El modelo final elegido es la **regresión logística con imputación KNN y pesos de clase**. En el test obtiene un F1 macro de 0.625 y un recall de riesgo alto de 0.711.

## Componentes del grupo
Raúl García Valero

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `data/enfermedad_cardiovascular.csv` | Dataset original (2254 pacientes, 28 variables) |
| `docs/evolucion.md` | Diario de la evolución del proyecto |
| `notebooks/01_eda.ipynb` | Análisis exploratorio de datos |
| `notebooks/02_modelado.ipynb` | Preprocesado, modelos, comparación y evaluación con el test |
| `requirements.txt` | Dependencias con versiones exactas |
| `.gitignore` | Archivos excluidos del control de versiones |
| `README.md` | Este documento |

## Instrucciones para reproducirlo

1. Clonar el repositorio y crear un entorno virtual:
   ```
   git clone https://github.com/raulgarciaph/practica1-ml-cardiovascular
   cd practica1-ml-cardiovascular
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Abrir los notebooks en VS Code o Jupyter con el kernel del entorno `.venv`.
3. Ejecutar `01_eda.ipynb` y después `02_modelado.ipynb` (Restart + Run All). Todos los procesos aleatorios usan la semilla 23, por lo que los resultados son reproducibles.

## Entorno de ejecución
Windows 11 y Python 3.12.3