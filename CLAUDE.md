# Estilo de trabajo de Omar (Lab de Aprendizaje Estadístico)

Todo el código y los notebooks nuevos deben seguir este estilo. Todo en español.

## Estructura del notebook
- Una carpeta por trabajo: `A## - Nombre` (actividades) o `T## - Laboratorio ...` (tareas). El dataset va en la misma carpeta y se lee con ruta relativa (`pd.read_csv("archivo.csv")`).
- Primera celda markdown: `# Título` y la tabla de datos:

```
|                |                  |
:----------------|------------------|
| **Nombre**     | Omar Mendoza     |
| **Fecha**      | dd/mm/2026       |
| **Expediente** | 757806           |
```

- Segunda celda: todos los imports juntos.
- Después: celda de código corta, luego celda markdown con la interpretación del resultado.

## Código
- Celdas cortas, de 3 a 15 líneas. Sin funciones de más ni clases; solo una función cuando se repite algo (`objetivo`, `graficar`, `varianza`).
- Casi sin comentarios. Si hay, una línea en minúsculas al inicio de la celda (`# 1. maximo de las predicciones`) o una muy corta junto al código.
- Nombres de variables en español: `datos`, `modelo`, `arbol`, `pipeline`, `kf`, `grid`, `resultados`, `objetivo`, `mejor`, `semilla`, `inicio`, `tiempo_grid`. Lo estándar en inglés: `X`, `y`, `X_train`, `X_test`, `y_train`, `y_test`.
- Datos con `print("Etiqueta:", valor)`; para comparar modelos, un `pd.DataFrame({...}).round(4)` como última línea de la celda.
- Semilla: `random_state=42` (a veces 0 o 1), siempre puesta.
- `warnings.filterwarnings("ignore")` cuando hay modelos que avisan (MLP, SVC).
- Gráficas con matplotlib simple: `plt.figure(figsize=...)`, `plt.xlabel`, `plt.ylabel`, `plt.legend()`, `plt.show()`. Seaborn casi no.

## Librerías que usa
- `pandas as pd`, `numpy as np`, `matplotlib.pyplot as plt`
- `statsmodels.api as sm` (OLS, `summary()`, p values)
- `scipy.stats` (norm, stats)
- sklearn:
  - `linear_model`: LinearRegression, LogisticRegression, Ridge, Lasso
  - `preprocessing`: StandardScaler, OneHotEncoder, OrdinalEncoder
  - `compose.ColumnTransformer`, `pipeline.Pipeline` (pasos con nombre: `("preprocessor", ...)`, `("modelo", ...)`, `("esc", ...)`, `("mlp", ...)`)
  - `model_selection`: train_test_split, KFold(n_splits=..., shuffle=True, random_state=42), GridSearchCV, RandomizedSearchCV, LeaveOneOut
  - `metrics`: roc_auc_score, accuracy_score, recall_score, precision_score, f1_score, confusion_matrix, classification_report, mean_squared_error, log_loss
  - SVC, MLPClassifier, DecisionTreeRegressor/Classifier, plot_tree, export_text, RandomForestRegressor, GradientBoostingRegressor, `utils.resample`, GaussianProcessRegressor
- `optuna` (TPESampler(seed=42), `optuna.logging.set_verbosity(optuna.logging.WARNING)`)
- `time` para medir cuánto tardan las búsquedas
- Variables categóricas: `pd.get_dummies(..., drop_first=True, dtype=int)` o `(col == "Yes").astype(int)`

## Patrones típicos
- Exploración: `print(datos.shape)`, `print("Nulos:", datos.isna().sum().sum())`, `print("Duplicados:", datos.duplicated().sum())`, `value_counts()`, `datos.head()`.
- CV a mano cuando hace falta: `for train_idx, test_idx in kf.split(X): ...` guardando en una lista y sacando `np.mean`/`np.std`.
- Hiperparámetros con GridSearchCV (`modelo__param` en el grid) u Optuna con una función `objetivo(trial)`.

## Markdown de interpretación
- Frases cortas, tono natural, de estudiante, sin acentos casi siempre y sin punto final.
- Siempre cita los números que salieron ("da R2 de 0.897", "tardo 175 segundos", "0.979 de AUC") y dice qué significa o por qué pasa.
- "por ciento" en lugar de "%". Nada de listas largas ni texto de relleno.
- Respuestas a preguntas teóricas: 1 a 4 líneas, explicación sencilla con ejemplos.
