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