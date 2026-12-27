# Procesamiento de EO Datacubes

Este repositorio presenta un flujo de trabajo reproducible para la **regularización de cubos de datos de Observación de la Tierra** (*Time-first, Space-later*), utilizando imágenes **Sentinel-2 Collection 1 L2A** (`sentinel-2-c1-l2a`) desde **Element84 Earth Search v1** y preparándolas para análisis fenológico y Aprendizaje Automático.

El área de estudio por defecto corresponde a una zona de **Chillán Viejo, Región de Ñuble, Chile** (`EPSG:32718`, UTM zona 18S), con soporte interactivo para seleccionar cualquier otra zona mediante mapa.

> **Nota:** El cuaderno está diseñado para ejecutarse en **Google Colab** (detecta automáticamente el entorno), y también puede ejecutarse de forma local con las dependencias geoespaciales configuradas.

## Contenido

- [Objetivo](#objetivo)
- [Flujo de trabajo](#flujo-de-trabajo)
- [Acceso rápido](#acceso-rápido)
- [Tecnologías](#tecnologías)
- [Requisitos](#requisitos)
- [Uso](#uso)
- [Estructura de datos](#estructura-de-datos)
- [Validaciones](#validaciones)
- [Limitaciones](#limitaciones)
- [Contribuciones](#contribuciones)
- [Autor](#autor)

## Objetivo

El cuaderno transforma adquisiciones Sentinel-2 irregulares en un cubo regularizado, libre de vacíos, armonizado espacialmente y estructurado para modelos de aprendizaje automático clásico o aprendizaje profundo:

- Selección interactiva del área de interés (ROI) y consulta STAC.
- Reproyección y armonización espacial a una grilla UTM común de 10 m.
- Calibración radiométrica (`scale` y `offset`) y enmascaramiento atmosférico con `SCL`.
- Cálculo vectorizado de índices espectrales (`NDVI`, `NDMI`).
- Regularización temporal cada 16 días, interpolación y suavizado *Savitzky-Golay*.
- Exploración visual estática e interactiva por fecha y por píxel.
- Validación de integridad, estructuración tensorial/tabular y zonificación con K-Means.

## Flujo de trabajo

El cuaderno [v2\_regularizacion\_cubos\_datos.ipynb](https://www.google.com/search?q=.%2Fv2_regularizacion_cubos_datos.ipynb) está organizado en **10 secciones secuenciales**:

### 1. Instalación de dependencias
Instala el ecosistema geoespacial, multidimensional y de visualización interactiva en Google Colab (`pystac-client`, `odc-stac`, `xarray`, `rioxarray`, `dask[distributed]`, `rasterio`, `geopandas`, `scipy`, `matplotlib`, `scikit-learn`, `leafmap`, `ipyleaflet`, `localtileserver`, `folium`, `pyproj`, `pandas`).

### 2. Importaciones, parámetros y cliente Dask
Centraliza todas las importaciones y constantes configurables en un único bloque:

- Catálogo STAC: `https://earth-search.aws.element84.com/v1`
- Colección: `sentinel-2-c1-l2a`
- `CRS_OBJETIVO = "EPSG:32718"` (WGS 84 / UTM zona 18S)
- `RESOLUCION_M = 10`
- `MAX_NUBOSIDAD = 30` (%)
- `SCALE_FACTOR = 0.0001` y `OFFSET_BOA = -0.1`
- `FRECUENCIA_TEMPORAL = "16D"`
- `N_CLUSTERS = 5`

Configura además el cliente local de **Dask** (`n_workers=2`, `threads_per_worker=2`, `memory_limit="4GB"`) y habilita los *widgets* personalizados cuando se ejecuta en Google Colab.

### 3. Selección interactiva del área de estudio (ROI)
Muestra un mapa interactivo con `leafmap` e `ipyleaflet` centrado en **Chillán Viejo** (`lat = -36.6291`, `lon = -72.1398`) para colocar un marcador sobre el punto de interés y calcular automáticamente `bbox_generado` con un radio configurable (`RADIO_KM_MARCADOR = 2.0 km`). Si no se dibuja marcador, se utiliza `BBOX_DEFECTO = [-72.30, -36.66, -72.12, -36.56]`.

### 4. Consulta STAC y vista previa RGB
Consulta la colección `sentinel-2-c1-l2a` (acceso público en AWS, sin autenticación ni firma de URLs) para el período ingresado (`YYYY-MM-DD/YYYY-MM-DD`, ej. `2023-03-01/2024-03-31`), filtrando por `eo:cloud_cover < 30` y ordenando por menor nubosidad.

Incluye una vista previa RGB en color real (cargada a `20 m` para mayor rapidez) de la escena más despejada.

### 5. Armonización espacial y cubo irregular
Carga las bandas de **Element84 Earth Search v1** con `odc.stac.load()` y las renombra a nomenclatura Sentinel-2 estándar:

| Activo Earth Search v1 | Variable en el cubo | Resolución nativa |
|---|---|---:|
| `blue` | `B02` | 10 m |
| `green` | `B03` | 10 m |
| `red` | `B04` | 10 m |
| `nir` | `B08` | 10 m |
| `swir16` | `B11` | 20 m |
| `scl` | `SCL` | 20 m |

- Reproyección a `EPSG:32718` y grilla uniforme de **10 m**.
- Remuestreo `bilinear` para bandas espectrales y `nearest` para `SCL`.
- Agrupación de adquisiciones del mismo día solar (`groupby="solar_day"`).
- Carga diferida respaldada por Dask (`chunks={"x": 1024, "y": 1024, "time": 1}`).

### 6. Calibración radiométrica, enmascaramiento e índices espectrales
1. **NoData y reflectancia BOA:** reemplaza el valor `0` por `NaN` y aplica la calibración radiométrica declarada en `sentinel-2-c1-l2a` (línea base de procesamiento ≥ 04.00, vigente desde el **25 de enero de 2022**), acotando el resultado a `[0.0, 1.0]`:

   $$\rho_{\text{BOA}} = \text{DN} \times 0.0001 - 0.1$$

2. **Enmascaramiento con `SCL`:** conserva únicamente las clases válidas `[4, 5, 6, 7]` (vegetación, suelo desnudo, agua y no clasificado).
3. **Índices espectrales vectorizados** (acotados a `[-1.0, 1.0]` con estabilidad numérica `eps = 1e-6`):

   $$\text{NDVI} = \frac{\text{B08} - \text{B04}}{\text{B08} + \text{B04} + \varepsilon}, \qquad \text{NDMI} = \frac{\text{B08} - \text{B11}}{\text{B08} + \text{B11} + \varepsilon}$$

### 7. Regularización temporal y suavizado fenológico
- **Remuestreo:** ventanas equidistantes de **16 días** (`16D`) usando la mediana por píxel.
- **Interpolación:** unificación de *chunks* temporales (`time: -1`), interpolación lineal e imputación de bordes (`bfill` / `ffill`).
- **Suavizado:** filtro *Savitzky-Golay* (`window_length = min(5, ...)`, `polyorder = 2`) aplicado de forma paralela con `xr.apply_ufunc` y materializado con `.compute()`.

### 8. Exploración visual y series temporales por píxel
- Comparación espacial de **NDVI** entre dos fechas seleccionadas por el usuario (verano e invierno).
- Mapa interactivo **Folium** sobre imagen satelital (`Esri World Imagery` / `CartoDB positron`) con capas RGBA de NDVI, control de capas y herramienta de marcador para copiar coordenadas `[lon, lat]`.
- Gráfico de reconstrucción fenológica de **NDVI** para un píxel específico (por defecto `lon = -72.258192, lat = -36.602174`, dentro de `BBOX_DEFECTO`).

### 9. Validación, estructuración ML y zonificación fenológica
Verifica la ausencia de valores `NaN` en las 7 variables dinámicas (`B02`, `B03`, `B04`, `B08`, `B11`, `NDVI`, `NDMI`) y genera dos estructuras estándar:

| Formato | Variable | Dimensiones | Uso principal |
|---|---|---:|---|
| Secuencial 3D | `X_secuencial` | `(N_píxeles, T, B)` | LSTM, 1D-CNN, Transformers |
| Tabular 2D | `X_tabular` | `(N_píxeles, T * B)` | Random Forest, XGBoost, K-Means |
| Cubo xarray | `cube_regular` | `(time, y, x)` por variable | Visualización y análisis geoespacial |

También genera nombres descriptivos para las columnas tabulares (`{variable}_{YYYY-MM-DD}`) y ejecuta una **zonificación fenológica no supervisada con K-Means** (`n_clusters=5`, `StandardScaler`, `random_state=42`, `n_init=10`), visualizando el mapa de clases y sus firmas medias de NDVI.

### 10. Cierre de recursos
Ejecuta `client.close()` para liberar correctamente los *workers* y la memoria del clúster local de Dask.

## Acceso rápido

- [v2\_regularizacion\_cubos\_datos.ipynb](https://www.google.com/search?q=.%2Fv2_regularizacion_cubos_datos.ipynb) — cuaderno principal (versión 2 reorganizada).

## Tecnologías

- Python
- Jupyter Notebook / Google Colaboratory
- STAC (`pystac-client`, Element84 Earth Search v1)
- `odc-stac`, `xarray`, `rioxarray`, `rasterio`, `geopandas`, `pyproj`
- `Dask` (`distributed`)
- `NumPy`, `Pandas`, `SciPy` (`savgol_filter`)
- `Scikit-learn` (`StandardScaler`, `KMeans`)
- `Matplotlib`, `Leafmap`, `ipyleaflet`, `Folium`

## Requisitos

Se recomienda **Python 3.10 o posterior**.

Para ejecutar localmente:

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter pystac-client odc-stac xarray rioxarray "dask[distributed]" \
            rasterio geopandas scipy matplotlib scikit-learn leafmap \
            ipyleaflet localtileserver folium pyproj pandas
jupyter notebook
```

En Windows:

```bash
.venv\Scripts\activate
```

En Google Colab basta con ejecutar la **Sección 1** del cuaderno.

## Uso

### Google Colab

1. Abre `v2_regularizacion_cubos_datos.ipynb` en Google Colaboratory.
2. Ejecuta la **Sección 1** (si Colab pide reiniciar sesión, haz clic en *Restart session* y continúa desde la **Sección 2**).
3. Ejecuta las secciones en orden del `2` al `10`.
4. Dibuja tu marcador en el mapa de la Sección 3 (opcional) e ingresa el rango de fechas cuando se solicite en la Sección 4 (ej. `2023-03-01/2024-03-31`).
5. Ingresa las fechas de verano e invierno en la Sección 8 y actualiza `lon_pto, lat_pto` si deseas inspeccionar otro píxel específico.

### Entorno local

```bash
git clone https://github.com/Zelaznog-J/regularization-EOdatacubes.git
cd regularization-EOdatacubes
python -m venv .venv
source .venv/bin/activate
pip install jupyter pystac-client odc-stac xarray rioxarray "dask[distributed]" \
            rasterio geopandas scipy matplotlib scikit-learn leafmap \
            ipyleaflet localtileserver folium pyproj pandas
jupyter notebook
```

Abre `v2_regularizacion_cubos_datos.ipynb` y ejecútalo secuencialmente.

## Estructura de datos

El proceso no modifica las adquisiciones originales; construye un cubo derivado con dimensiones armonizadas:

```text
Variables: B02, B03, B04, B08, B11, NDVI, NDMI
Dimensiones por variable: (time, y, x)
- time: fechas equidistantes cada 16 días
- y: filas espaciales (Norte UTM)
- x: columnas espaciales (Este UTM)

Parámetros por defecto:
- Área de estudio: Chillán Viejo, Región de Ñuble, Chile
- Colección: sentinel-2-c1-l2a (Earth Search v1)
- Resolución espacial: 10 m
- CRS: EPSG:32718 (UTM zona 18S)
- Intervalo temporal: 16 días
- Umbral de nubosidad: < 30%
```

## Validaciones

Antes de exportar o entrenar modelos, conviene comprobar:

- Cobertura espacial del `bbox_agricola` seleccionado (y que `lon_pto, lat_pto` esté dentro del área).
- Ausencia de valores `NaN` tras la regularización temporal.
- Consistencia de dimensiones `(Y, X, T, B)` y de la equidistancia temporal de 16 días.
- Distribución física de reflectancias (`[0, 1]`) e índices (`[-1, 1]`) tras aplicar `OFFSET_BOA = -0.1`.
- Impacto del relleno temporal en períodos con nubosidad persistente.

## Limitaciones

- La disponibilidad y latencia de datos dependen del catálogo STAC externo de Element84 Earth Search v1.
- La nubosidad persistente puede requerir interpolación en ventanas prolongadas.
- Las ventanas de 16 días pueden agrupar condiciones fenológicas distintas.
- La máscara `SCL` puede contener errores de clasificación (nubes delgadas o sombras).
- El suavizado *Savitzky-Golay* puede atenuar picos extremos o generar oscilaciones en los bordes.
- Los parámetros por defecto (`EPSG:32718`, `BBOX_DEFECTO`) están ajustados para Chillán Viejo, Región de Ñuble, Chile.

## Contribuciones

Las contribuciones son bienvenidas:

1. Crea una rama para la modificación.
2. Realiza cambios claros y documentados.
3. Ejecuta el cuaderno o una prueba equivalente.
4. Abre un *issue* o envía un *pull request*.

## Autor

[Javiera González](https://github.com/Zelaznog-J)
