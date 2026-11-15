# Evolución del proyecto

## 2026-11-10 - Inicio, creación del entorno
- Se ha creado el entorno de trabajo, .gitignore.
- Creados 9 issues a partir del apartado 3 del enunciado.

## 2026-11-10 · Análisis exploratorio: estructura (#1)

### Estructura
- **2254 pacientes y 28 variables**, como indica el enunciado.
- Los tipos de las columnas coinciden con el diccionario del enunciado.
- **Sin filas duplicadas.**

### Problemática: valores nulos
4 variables numéricas tienen valores ausentes:

| Variable | Nulos | % del total |
|---|---|---|
| `horas_sueno_diarias` | 180 | 8,0 |
| `proteina_c_reactiva` | 157 | 7,0 |
| `colesterol_ldl` | 135 | 6,0 |
| `glucosa_ayunas` | 112 | 5,0 |

### Problemática: desequilibrio de clases
La variable objetivo `riesgo_cardiovascular` no está equilibrada:

| Clase | Significado | % |
|---|---|---|
| 0 | Riesgo bajo | 50,00 |
| 1 | Riesgo moderado | 29,99 |
| 2 | Riesgo alto | 20,01 |

## 2026-11-11 · Análisis exploratorio: estructura (#1)

- 4 variables con un 5–8 % de ausentes: `horas_sueno_diarias`, `proteina_c_reactiva`, `colesterol_ldl` y `glucosa_ayunas`.
- 533 pacientes (23,6 %) tienen al menos un ausente; a la mayoría solo les falta un dato.
- Por clase, los porcentajes son parecidos. La mayor diferencia es en `glucosa_ayunas` (4,4 % en riesgo bajo frente a 6,9 % en riesgo alto), que es pequeña.
- **Decisión:** no eliminar pacientes (se perdería casi una cuarta parte del dataset) → **imputar**.


## 2026-11-12 · Análisis exploratorio: valores imposibles (#1)

Se han estudiado los valores que no pueden existir por la física, por la definición de la variable o por la población del estudio (adultos).

**Valores imposibles detectados**
- Negativos en `colesterol_hdl`, `trigliceridos` y `consumo_alcohol_semanal`.
- `edad` < 18 en un estudio de población adulta.
- `indice_masa_corporal` < 12.
- `frecuencia_ejercicio_semanal` > 7 días por semana.
- `frecuencia_cardiaca_reposo` < 30 lpm.

**Decisiones**
- `perimetro_cintura` y `hemoglobina_glicosilada`: **sin límite**, pese a sus valores tan bajos. No hay un salto que los separe del resto, sino una cola continua → se tratarán como atípicos.
- Los pacientes con cintura < 50 cm **no son coherentes con su IMC**. Pendiente: correlación entre cintura e IMC en todo el dataset (bloque 10).

## 2026-11-13 · Análisis exploratorio: valores fuera de rango (#1)

**Valores fuera de rango** (reglas definidas en `RANGOS_VALIDOS`):

| Variable | Regla | Pacientes |
|---|---|---|
| `edad` | < 18 | 4 |
| `colesterol_hdl` | < 0 | 4 |
| `trigliceridos` | < 0 | 4 |
| `consumo_alcohol_semanal` | < 0 | 177 |
| `frecuencia_ejercicio_semanal` | > 7 | 41 |
| `indice_masa_corporal` | < 12 | 13 |
| `frecuencia_cardiaca_reposo` | < 30 | 2 |

**Decisiones**
- HDL y triglicéridos: no hay ceros exactos, así que basta con detectar los negativos (`< 0`).
- `consumo_alcohol_semanal`: los 177 negativos forman una cola continua y solo hay 7 ceros en todo el dataset. Se recortaran a 0 para no tratarlos como ausentes.

## 2026-11-14 · Análisis exploratorio: cierre de valores imposibles (#1)

- `frecuencia_ejercicio_semanal`: los 41 valores > 7 están casi todos pegados al límite y solo hay 5 sietes exactos. Mismo patrón que el alcohol → **se recortarán a 7**.
- La variable tiene decimales pese a medirse en días por semana → se interpreta como una media semanal.

**Tratamiento decidido para los valores imposibles**

| Tratamiento | Variables |
|---|---|
| Convertir en `NaN` e imputar | `edad`, `colesterol_hdl`, `trigliceridos`, `indice_masa_corporal`, `frecuencia_cardiaca_reposo` |
| Recortar al límite | `consumo_alcohol_semanal` (a 0), `frecuencia_ejercicio_semanal` (a 7) |

## 2026-11-14 · Análisis exploratorio: valores atípicos (#1)

- Regla de 1,5·IQR. 5 variables concentran los atípicos: colesterol total, ácido úrico, sistólica, triglicéridos y PCR.
- Sus atípicos por arriba se reparten por clase como el dataset (≈ 50/30/20), **salvo la PCR**: 32,6 % de riesgo alto frente al 20 %.
- **Decisión:** no eliminar pacientes; reducir la influencia de los atípicos con `RobustScaler`. Variante opcional: recortar al IQR las 4 variables "de ruido" (no la PCR).
- Librería añadida: matplotlib (boxplots).

## 2026-11-14 · Análisis exploratorio: distribuciones por clase (#1)
- Las 19 variables numéricas varían de forma monótona con el riesgo y en la dirección clínica esperada.
- Ninguna separa las clases por sí sola (diferencias de medianas < 1 IQR). Las que más: alcohol, HbA1c y PCR.
- 5 variables asimétricas a la derecha (PCR, triglicéridos, colesterol total, sistólica y ácido úrico): sus atípicos son la cola de la distribución.
- **Variante de preprocesado a comparar:** `log1p` en las 5 variables asimétricas.

## 2026-11-14 · Análisis exploratorio: categóricas y booleanas (#1)
- Booleanas (solo 0/1) y nominales (solo los valores del enunciado) sin errores de calidad.
- Las 5 booleanas casi duplican el % de riesgo alto. Estatinas y antihipertensivos: asociación no causal (se recetan a quien ya tiene riesgo).
- **Codificación decidida:** `nivel_actividad` → ordinal (orden a mano); `tipo_alimentacion` y `antecedentes_familiares_tipo` → one-hot.

## 2026-11-14 · Análisis exploratorio: correlaciones e incoherencias (#1)
- Las variables numéricas son independientes entre sí (correlación máxima 0,11), incluso parejas que en la clínica están muy relacionadas: cintura ↔ IMC (0,04) y glucosa ↔ HbA1c (0,05).
- Incoherencias entre variables: LDL + HDL > colesterol total en el 24,8 %, antihipertensivos sin hipertensión en el 21,2 %, diastólica ≥ sistólica en el 2,0 %…
- **Decisión:** no corregir las incoherencias (no se sabe qué variable es la errónea) y documentarlas como limitación. No hace falta selección de características (no hay redundancia).

### 2026-11-14 · Esquema de validación

- Se crea `notebooks/02_modelado.ipynb` para la validación, el preprocesado y los modelos.
- Se separa un 20 % de test estratificado (451 pacientes), que no se usará hasta la evaluación final.
- Sobre el 80 % de entrenamiento (1803), validación cruzada estratificada de 5 pliegues con semilla fija, común a todos los modelos para que la comparación sea justa.

### 2026-11-14 · Valores imposibles y recortes

- Función `corregir_valores` envuelta en `FunctionTransformer`.
- Edad, HDL, triglicéridos, IMC y FC en reposo fuera de rango → NaN (22 en train).
- Alcohol negativo → 0; ejercicio > 7 → 7.
- Comprobado con tablas antes/después sobre `X_train`.

### 2026-11-14 · Imputación

- 9 variables numéricas con huecos en train: 4 con ausentes originales (LDL, glucosa, sueño, PCR) y 5 con los imposibles del bloque 14. Las variables de texto no tienen nulos.
- Se comparan dos estrategias: mediana (`SimpleImputer`) y KNN (`KNNImputer`, k = 5, con `RobustScaler` antes).
- La mediana pone el mismo valor a todos los huecos; KNN adapta el relleno a cada paciente.
- Las dos quedan como variantes de preprocesado; las elegirá la validación cruzada.

### 2026-11-14 · Preprocesado completo

- Columnas separadas en 4 grupos: 19 continuas, 5 binarias, 1 ordinal (`nivel_actividad`) y 2 nominales.
- `ColumnTransformer`: continuas → RobustScaler + imputación; binarias sin cambios; ordinal con orden explícito; nominales con one-hot.
- Función `crear_preprocesador("mediana" | "knn")` que monta el pipeline completo (corrector + ColumnTransformer).
- Resultado: 33 columnas y 0 nulos en las dos variantes.

### 2026-11-15 · Desbalanceo 

- Dos estrategias: `class_weight="balanced"` (pesos 0.67 / 1.11 / 1.66) y SMOTE (iguala las clases a 901 en train).
- SMOTE va después del preprocesado, dentro del `Pipeline` de imblearn, para que solo afecte a los pliegues de entrenamiento.
- Función `crear_pipeline(modelo, imputacion, desbalanceo)` para montar todas las combinaciones.
- Se descarta el clasificador KNN como modelo, porque no admite pesos de clase.


### 2026-11-15 · Métricas, búsqueda de hiperparámetros y regresión logística

- Métricas: **F1 macro** (selección de hiperparámetros), **recall de riesgo alto** (métrica clínica clave: un falso negativo en riesgo alto es el error más grave) y **balanced accuracy**.
- No se selecciona directamente por el recall de riesgo alto: un modelo que dijera "riesgo alto" a todos tendría recall 1 y sería inútil.
- Función `evaluar`: `RandomizedSearchCV` (máx. 20 configuraciones) sobre el mismo `cv` de 5 pliegues, con `return_train_score` para detectar sobreajuste.
- Error: el `Pipeline` de imblearn no admite pipelines anidados como pasos. Se corrige sacando los pasos del preprocesador (`.steps`) para dejar la cadena plana.
- Regresión logística, en las 4 variantes: F1 macro ≈ 0.65 y recall de riesgo alto ≈ 0.78. Las diferencias entre variantes son menores que la desviación entre pliegues. Sin sobreajuste (train ≈ 0.68).


### 2026-11-15 · Árbol, ensambles y elección del modelo final

- Se crea `evaluar_variantes` para evaluar cada modelo en las 4 variantes (mediana/KNN × pesos/SMOTE) sin repetir código. Se usa un apartado del notebook por modelo.
- Árbol de decisión: F1 macro ≈ 0.54. Es el peor y el que más sobreajusta; la búsqueda eligió hojas de 10–20 pacientes.
- Random Forest: F1 macro 0.64–0.66. Mejora mucho al árbol, pero empata con la logística. Funciona mejor con pesos que con SMOTE.
- HistGradientBoosting: F1 macro 0.655–0.661, el más estable entre variantes, pero recall de riesgo alto de 0.68–0.73. Eligió `min_samples_leaf = 40`, el borde del rango (posible mejora: más regularización).
- AdaBoost: F1 macro 0.615–0.655. Algunas configuraciones fallaron (worse than random), porque los pesos de clase chocan con sus propios pesos. Es el único en el que SMOTE gana a los pesos.
- Comparación de las 20 combinaciones: las 14 primeras empatan en F1 macro (0.638–0.661, dentro de la desviación).
- Modelo final: **regresión logística con KNN y pesos**. Empata con Random Forest en F1 macro y recall de riesgo alto, pero su recall es estable en las 4 variantes (0.77–0.78), apenas sobreajusta (0.02 frente a 0.25) y es más simple e interpretable.


### 2026-11-15 · Evaluación final con el test

- Se entrena la regresión logística (KNN + pesos, C elegido por CV) con todo el train y se evalúa una única vez con el test.
- Test: F1 macro 0.625, recall de riesgo alto 0.711, balanced accuracy 0.635. Algo por debajo de la CV (efecto de seleccionar el mejor de 20 combinaciones), sin desplome.
- La clase moderada es la más difícil (F1 0.454). Solo 5 de 90 pacientes de riesgo alto se clasifican como bajo.
- Los coeficientes son coherentes con la clínica: alcohol, HbA1c, hipertensión y tabaco suben el riesgo; ejercicio y función renal lo bajan. Estatinas y antihipertensivos son marcadores de tratamiento, no causas.


### 2026-11-15 · Conclusiones y cierre del modelado

- Cuatro modelos empatan en F1 macro (0.64–0.66) y el árbol queda por debajo (≈ 0.54). Se mantiene la regresión logística como modelo final por estabilidad, poco sobreajuste e interpretabilidad.
- Que los ensambles no mejoren a un modelo lineal indica que el riesgo se explica como una suma de efectos pequeños de muchas variables.
- Limitaciones: la clase moderada es difícil de separar, las incoherencias entre variables del EDA no se corrigen porque no se sabe cuál de las dos es la errónea (dataset probablemente sintético). En HistGradientBoosting `min_samples_leaf` quedó en el borde del rango.