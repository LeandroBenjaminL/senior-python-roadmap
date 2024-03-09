# ⚡ FastAPI + Pandas — APIs y datos

> Stack que usás en Datlas para servir datos procesados vía API REST.
> FastAPI es el framework web, Pandas es el motor de datos.

---

## 1. FastAPI — el framework web

📖 **In English:** FastAPI is a modern Python web framework with automatic OpenAPI docs, Pydantic validation, and native async support. It's the standard for building data APIs in Python.


### ¿Qué es FastAPI?

Framework de Python para construir APIs REST. Características principales:

- **Async desde el vamos** — soporta `async/await` nativo
- **Validación automática** — con Pydantic debajo
- **Documentación automática** — `/docs` (Swagger) y `/redoc`
- **Type hints como contrato** — los tipos de Python definen la API
- **Rendimiento** — compite con Node.js y Go

### Instalación

```bash
pip install fastapi uvicorn
```

- `fastapi` — el framework
- `uvicorn` — el servidor ASGI (el que corre la app)

### Hola mundo en FastAPI

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"mensaje": "Hola, mundo"}
```

Para correrlo:

```bash
uvicorn main:app --reload
#                   ^^^^^^ recarga automática al cambiar código
```

Visitás `http://localhost:8000` y ves el JSON. Visitás `http://localhost:8000/docs` y ves Swagger.

### Métodos HTTP en FastAPI

```python
@app.get("/items")          # GET    → obtener recursos
@app.post("/items")         # POST   → crear recurso
@app.put("/items/{id}")     # PUT    → actualizar recurso completo
@app.patch("/items/{id}")   # PATCH  → actualizar parcial
@app.delete("/items/{id}")  # DELETE → borrar recurso
```

### Parámetros de ruta y query

```python
# Parámetro de ruta: /usuarios/42
@app.get("/usuarios/{user_id}")
def get_usuario(user_id: int):
    return {"id": user_id}

# Parámetros de query: /items?skip=0&limit=10
@app.get("/items")
def list_items(skip: int = 0, limit: int = 10):
    return items[skip : skip + limit]
```

**La magia:** FastAPI usa el type hint (`int`) para validar y convertir automáticamente. Si mandás `"abc"` donde espera `int`, devuelve error 422 sin que escribas una línea de validación.

### Request Body (POST con JSON)

```python
from pydantic import BaseModel


class Item(BaseModel):
    nombre: str
    precio: float
    disponible: bool = True  # valor por defecto


@app.post("/items")
def crear_item(item: Item):
    # item ya viene validado por Pydantic
    return {"mensaje": f"Item '{item.nombre}' creado", "precio": item.precio}
```

**Pydantic** — definís modelos con tipos, y FastAPI valida automáticamente que el JSON que te mandan cumpla con el esquema.

### Path operations con archivos

```python
from fastapi import UploadFile, File

@app.post("/upload")
async def upload_csv(file: UploadFile = File(...)):
    contenido = await file.read()
    # procesar contenido...
    return {"filename": file.filename, "size": len(contenido)}
```

### Errores HTTP

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item no encontrado")
    return items[item_id]
```

### Lo mismo con código de Datlas

En Datlas tenés algo como:

```python
from fastapi import FastAPI, UploadFile, File, HTTPException
from pydantic import BaseModel
import pandas as pd

app = FastAPI(title="Datlas API")


class DatasetResponse(BaseModel):
    filename: str
    filas: int
    columnas: list[str]
    nulos: dict


@app.post("/dataset/upload", response_model=DatasetResponse)
async def upload_dataset(file: UploadFile = File(...)):
    """Sube un CSV y devuelve un resumen del dataset."""
    if not file.filename.endswith(".csv"):
        raise HTTPException(400, "Solo se aceptan archivos CSV")

    df = pd.read_csv(file.file)
    nulos = {col: int(df[col].isna().sum()) for col in df.columns}

    return DatasetResponse(
        filename=file.filename,
        filas=len(df),
        columnas=list(df.columns),
        nulos=nulos,
    )
```

---

## 2. FastAPI vs Flask (por si preguntan)

📖 **In English:** FastAPI is async-first with automatic validation and docs. Flask is simpler with more plugins. For data-heavy APIs with Pydantic models, FastAPI is the better choice.


| Característica | FastAPI | Flask |
|---|---|---|
| Async | ✅ Nativo (`async/await`) | ❌ Sincrónico (extensiones aparte) |
| Validación | ✅ Pydantic automática | ❌ Manual o con extensiones |
| Docs automáticos | ✅ Swagger + ReDoc | ❌ No tiene |
| Rendimiento | Alto (uvicorn) | Menor (Werkzeug) |
| Type hints | ✅ Obligatorio | ❌ No usa |
| Curva de aprendizaje | Media | Baja |

**Si te preguntan por qué FastAPI:** _"Porque validación automática, documentación Swagger sin configurar nada, y async nativo. Para una API de datos es mucho más productivo."_

---

## 3. Uvicorn — el servidor

📖 **In English:** Uvicorn is the ASGI server that runs FastAPI. It uses uvloop for fast async event loop handling. Run with --reload for development and --workers for production.


FastAPI no se sirve solo, necesita un servidor ASGI. Uvicorn es el estándar.

```bash
# Desarrollo (con recarga)
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Producción (con workers)
uvicorn main:app --workers 4
```

- `main:app` = archivo `main.py`, variable `app`
- `--reload` = recarga automática al cambiar código (solo dev)
- `--workers 4` = 4 procesos paralelos (producción)

---

## 4. Pandas — el motor de datos

📖 **In English:** Pandas is the core data manipulation library in Python. Key concepts: DataFrame (2D table), Series (1D column), groupby operations, merging datasets, and reading/writing CSV/JSON/Excel.


### ¿Qué es Pandas?

Biblioteca de Python para manipulación y análisis de datos. El **estándar de la industria**.

```bash
pip install pandas
```

### El DataFrame (el corazón de Pandas)

Es una tabla como las de Excel o SQL:

```python
import pandas as pd

datos = {
    "nombre": ["Leandro", "Ana", "Carlos"],
    "edad": [30, 25, 35],
    "ciudad": ["Buenos Aires", "Córdoba", "Rosario"],
}

df = pd.DataFrame(datos)
print(df)
```

Salida:

```
    nombre  edad        ciudad
0  Leandro    30  Buenos Aires
1      Ana    25       Córdoba
2   Carlos    35       Rosario
```

### Leer archivos

```python
df = pd.read_csv("datos.csv")              # CSV
df = pd.read_excel("datos.xlsx")           # Excel
df = pd.read_json("datos.json")            # JSON
df = pd.read_sql("SELECT * FROM tabla", conexion)  # SQL
```

### Exploración rápida

```python
df.head()            # primeras 5 filas
df.info()            # tipos de datos, nulos, memoria
df.describe()        # estadísticas (media, min, max, etc.)
df.shape             # (filas, columnas)
df.columns           # nombres de columnas
df.dtypes            # tipos de cada columna
```

### Seleccionar columnas

```python
df["nombre"]             # una columna → Series
df[["nombre", "edad"]]   # varias columnas → DataFrame
df.nombre                # atajo (solo nombres válidos)
```

### Filtrar filas

```python
mayores = df[df["edad"] >= 30]
#        ^^^^^^^^^^^^^^^^ condición → True/False por fila

# Múltiples condiciones
filtro = df[(df["edad"] >= 25) & (df["ciudad"] == "Córdoba")]
#                                     ^^ "y" lógico (no "and")
```

### Valores nulos (esto es clave en Datlas)

```python
df.isna()              # tabla de True/False donde hay nulo
df.isna().sum()        # cuántos nulos por columna
df.isna().sum().sum()  # total de nulos en todo el DF

# Eliminar nulos
df.dropna()                     # filas con cualquier nulo
df.dropna(subset=["email"])     # solo nulos en "email"

# Rellenar nulos
df.fillna(0)                                 # con cero
df["edad"].fillna(df["edad"].mean())         # con la media
df["nombre"].fillna("DESCONOCIDO")           # con un texto
```

### Outliers (detección básica con IQR)

```python
Q1 = df["precio"].quantile(0.25)
Q3 = df["precio"].quantile(0.75)
IQR = Q3 - Q1

limite_inferior = Q1 - 1.5 * IQR
limite_superior = Q3 + 1.5 * IQR

outliers = df[(df["precio"] < limite_inferior) | (df["precio"] > limite_superior)]
```

### Duplicados

```python
df.duplicated()              # True/False por fila duplicada
df.duplicated().sum()        # cuántos duplicados
df.drop_duplicates()         # eliminar duplicados
df.drop_duplicates(subset=["email"])  # solo basado en una columna
```

### Agrupar (como GROUP BY de SQL)

```python
df.groupby("ciudad")["edad"].mean()   # edad promedio por ciudad
df.groupby("ciudad").agg({            # múltiples agregaciones
    "edad": ["mean", "min", "max"],
    "nombre": "count",
})
```

### Ordenar

```python
df.sort_values("edad")                # ascendente
df.sort_values("edad", ascending=False)  # descendente
df.sort_values(["ciudad", "edad"])    # por múltiples columnas
```

### Transformaciones

```python
# Normalización Min-Max
df["edad_norm"] = (df["edad"] - df["edad"].min()) / (df["edad"].max() - df["edad"].min())

# Crear columna nueva
df["edad_categoria"] = df["edad"].apply(
    lambda x: "joven" if x < 30 else "adulto"
)
```

---

## 5. Pandas aplicado a Datlas

📖 **In English:** Pandas is the core data manipulation library in Python. Key concepts: DataFrame (2D table), Series (1D column), groupby operations, merging datasets, and reading/writing CSV/JSON/Excel.


### El flujo típico

```python
import pandas as pd

def limpiar_dataset(df: pd.DataFrame) -> pd.DataFrame:
    """Pipeline de limpieza típico de Datlas."""

    # 1. Detectar y reportar nulos
    nulos = df.isna().sum().to_dict()
    logger.info(f"Nulos detectados: {nulos}")

    # 2. Eliminar duplicados
    antes = len(df)
    df = df.drop_duplicates()
    logger.info(f"Duplicados eliminados: {antes - len(df)}")

    # 3. Tipos correctos
    if "fecha" in df.columns:
        df["fecha"] = pd.to_datetime(df["fecha"], errors="coerce")

    # 4. Normalizar columnas numéricas
    for col in df.select_dtypes(include=["float64", "int64"]):
        if col != "id":  # no normalizar IDs
            df[f"{col}_norm"] = (df[col] - df[col].min()) / (df[col].max() - df[col].min())

    return df
```

### Procesar CSV en chunks (para archivos grandes)

```python
# Sin chunks: carga TODO en memoria
df = pd.read_csv("datos.csv")  # explota si el archivo es gigante

# Con chunks: procesa de a pedazos
chunks = []
for chunk in pd.read_csv("datos_gigante.csv", chunksize=10000):
    chunk_procesado = limpiar_dataset(chunk)
    chunks.append(chunk_procesado)

df_final = pd.concat(chunks)
```

**Esto es exactamente lo que resolviste en Datlas** — procesar archivos grandes sin morir en el intento.

---

## 6. FastAPI + Pandas juntos (como en Datlas)

📖 **In English:** Pandas is the core data manipulation library in Python. Key concepts: DataFrame (2D table), Series (1D column), groupby operations, merging datasets, and reading/writing CSV/JSON/Excel.


```python
from fastapi import FastAPI, UploadFile, File
from fastapi.responses import JSONResponse
import pandas as pd
import logging

logger = logging.getLogger(__name__)
app = FastAPI(title="Datlas API")


@app.post("/analizar")
async def analizar_csv(file: UploadFile = File(...)):
    """Sube un CSV y devuelve análisis básico."""
    try:
        df = pd.read_csv(file.file)

        return {
            "filename": file.filename,
            "shape": {"filas": len(df), "columnas": len(df.columns)},
            "columnas": list(df.columns),
            "nulos_por_columna": df.isna().sum().to_dict(),
            "duplicados": int(df.duplicated().sum()),
            "estadisticas": df.describe().to_dict() if len(df) > 0 else {},
        }
    except Exception as e:
        logger.error(f"Error procesando {file.filename}: {e}")
        return JSONResponse(
            status_code=400,
            content={"error": f"No se pudo procesar el archivo: {str(e)}"},
        )
```

---

## 7. Lo que suma puntos en la entrevista

📖 **In English:** Show you understand FastAPI's dependency injection system, Pydantic v2 models, async endpoint patterns, and how to serve Pandas data efficiently through a REST API.


- _"FastAPI valida automáticamente con Pydantic usando solo type hints"_
- _"Pandas lee CSV, Excel, JSON, SQL — y procesa en chunks para no morir con archivos grandes"_
- _"Uso `df.isna().sum()` para detectar nulos y `drop_duplicates()` para limpiar"_
- _"Los endpoints con `UploadFile` reciben archivos directo sin configurar nada extra"_
- _"Swagger en `/docs` viene gratis — los tests manuales son mucho más rápidos"_

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| endpoint | punto de acceso | API endpoint URL |
| schema | esquema | Pydantic data schema / model |
| dependency injection | inyección de dependencias | FastAPI DI system |
| serialization | serialización | JSON serialization with Pydantic |
| async | asíncrono | async/await endpoint |
| middleware | middleware | request/response middleware pipeline |
| validation | validación | Pydantic field validation |
| route | ruta | API route decorator |
