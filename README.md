# Pipeline de Preparación de Datos - Permisos de Construcción (DIQ)

Este repositorio contiene un pipeline completo de preparación y limpieza de datos ("Data Preparation Pipeline") aplicado a un dataset de permisos de construcción. El objetivo es transformar datos crudos con problemas de calidad en un conjunto de datos limpio, consistente y listo para el análisis o modelado.

## 📂 Descripción del Dataset

El dataset original (`building_permits.csv`) contiene registros de permisos de construcción, incluyendo información sobre:
- **Identificación**: Número de permiso, fechas de solicitud y emisión.
- **Ubicación**: Dirección, bloque, lote, vecindario, coordenadas (Latitud/Longitud).
- **Detalles de Construcción**: Tipo de construcción, uso existente y propuesto, número de pisos, unidades.
- **Costos**: Estimados y revisados.
- **Estado**: Estado actual del permiso (completado, emitido, etc.).

**Salida**: El pipeline genera un archivo limpio llamado `new_dataset.csv`.

## 🛠️ Tecnologías y Librerías

El proyecto está desarrollado en Python utilizando las siguientes librerías principales:
- **Pandas & NumPy**: Manipulación y análisis de datos.
- **Matplotlib & Seaborn**: Visualización de datos.
- **YData Profiling**: Generación automática de informes de perfilado.
- **Scikit-learn**: Algoritmos de imputación (`KNNImputer`, `IterativeImputer`) y regresión (`LinearRegression`, `IsolationForest`) para limpieza y detección de anomalías.
- **RecordLinkage**: Deduplicación avanzada y emparejamiento de registros difusos.

## 🚀 Fases del Pipeline

El notebook `data_preparation_pipeline.ipynb` estructura el proceso en las siguientes etapas:

### 1. Exploración y Perfilado de Datos (Data Exploration & Profiling)
- Carga inicial y análisis de la estructura del dataset (dimensiones, tipos de datos).
- Identificación de valores únicos y recuentos.
- Análisis estadístico de variables numéricas y categóricas.
- Visualización de distribuciones.
- Generación de un reporte exhaustivo con `ProfileReport`.

### 2. Evaluación de Calidad de Datos (Data Quality Assessment)
- Detección de tipos de datos incorrectos.
- Identificación de reglas de negocio rotas (ej. Fecha de emisión posterior a la de expiración).
- Análisis de valores nulos (conteo y porcentaje por columna).
- Detección de duplicados exactos.
- Identificación preliminar de outliers utilizando el Rango Intercuartílico (IQR).

### 3. Limpieza de Datos (Data Cleaning)

#### A. Transformación y Estandarización
- **Ingeniería de características**: Creación de `Street Address` combinando número, nombre y sufijo.
- **Filtrado**: Eliminación de columnas con más del 80% de datos faltantes.
- **Conversión de tipos**: Estandarización de todas las fechas a datetime y numéricos a float/int.
- **Normalización de texto**: Convertir cadenas a minúsculas y eliminar espacios extra.
- **Geocodificación inversa**: Extracción de Latitud y Longitud desde la columna `Location`.
- **Consistencia**: Unificación de categorías (e.g., agrupar tipos de viviendas).

#### B. Detección y Corrección de Errores (Imputación Avanzada)
Se aplicaron diversas estrategias para tratar valores faltantes (NaN):
- **Lógica condicional**: Imputación de fechas (`Completed Date`, `Issued Date`) basada en el estado del permiso.
- **KNN Imputer**: Para variables numéricas como `Number of Existing Stories` y `Existing Units`.
- **Regresión Lineal**: 
    - Predicción de `Latitude` y `Longitude` basada en la dirección.
    - Predicción de `Zipcode` y `Supervisor District` basada en coordenadas geográficas.
- **Imputación Iterativa (MICE)**: Para variables categóricas complejas como `Existing Use` y tipos de construcción.
- **Interpolación**: Para costos revisados.
- **Moda/Mediana**: Para vecindarios y unidades propuestas.

#### C. Gestión de Outliers
- Re-evaluación de outliers tras la limpieza.
- Uso de **Isolation Forest** para detección multivariante de anomalías.
- Corrección de outliers extremos en variables como número de pisos reemplazándolos por la mediana.

### 4. Deduplicación de Datos
- Eliminación de duplicados exactos.
- Implementación de **RecordLinkage** para detectar duplicados difusos basándose en similitud de atributos clave (`Permit Number`, `Street Address`, `Neighborhood`).

### 5. Verificación Final
- Evaluación final de métricas de calidad: Completitud, Exactitud, Consistencia, Unicidad y Actualidad.
- Generación del archivo final limpio.

##  ▶️ Cómo ejecutar

1. Instalar las dependencias listadas en el notebook:
   ```bash
   pip install pandas numpy matplotlib seaborn ydata-profiling scikit-learn recordlinkage
   ```
2. Ejecutar el notebook `data_preparation_pipeline.ipynb` secuencialmente.
3. El resultado se guardará en `new_dataset.csv`.
