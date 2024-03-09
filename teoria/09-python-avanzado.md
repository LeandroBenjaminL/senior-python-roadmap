# 🐍 Python Avanzado — para el nivel senior

> Lo que separa a un junior de un senior en Python es entender **cómo funciona** el lenguaje
> por debajo, no solo qué sintaxis usar. Este archivo cubre los temas que probablemente
> ya conocés superficialmente pero necesitás dominar en profundidad.
>
> **Peso en entrevista:** 🔴 Alto — asyncio GIL concurrent.futures sale casi siempre.
> Descriptors y metaclases 🟢 (saber que existen y para qué sirven, no usarlos todos los días).

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Decoradores avanzados | Fábrica de decoradores, @wraps, decoradores de clase |
| 2 | Context managers | @contextmanager, ExitStack, context managers asíncronos |
| 3 | Async/await profundo | Event loop, tasks, gather, semaphore, queue, cancelación |
| 4 | Concurrencia real | threading vs multiprocessing vs asyncio, GIL, concurrent.futures |
| 5 | Descriptors | **get**, **set**, **delete**, property por abajo |
| 6 | Metaclases (justo lo necesario) | type(), **new**, **call**, cuándo SÍ y cuándo NO |
| 7 | Typing avanzado | Protocol, Literal, TypedDict, TypeVar, overload, Generic |
| 8 | Performance profiling | cProfile, memory_profiler, py-spy, **slots**, generadores |
| 9 | Patrones de diseño en Python | Singleton, Factory, Repository, Observer |
| 10 | Serialización avanzada | pickle, JSON custom, dataclasses, **getstate**/**setstate** |

---

## 1. 🎨 Decoradores avanzados

📖 **In English:** Decorators wrap functions to add behavior: logging, timing, caching, authentication. Advanced: decorators with arguments (@decorator(args)), class-based decorators with __call__, and stacking multiple decorators.


### 1.1 Decorador básico (repaso)

Un decorador es una función que recibe otra función y devuelve una función modificada.

```python
def mi_decorador(func):
    def wrapper(*args, **kwargs):
        print("Antes de llamar a la función")
        resultado = func(*args, **kwargs)
        print("Después de llamar a la función")
        return resultado
    return wrapper

@mi_decorador
def saludar(nombre):
    return f"Hola {nombre}"
```

### 1.2 @wraps — preservar metadatos

Sin `@wraps`, la función decorada pierde su nombre, docstring y firma:

```python
from functools import wraps

def mi_decorador(func):
    @wraps(func)                     # ← preserva __name__, __doc__, __module__
    def wrapper(*args, **kwargs):
        print("Antes")
        return func(*args, **kwargs)
    return wrapper
```

**¿Por qué importa?** Sin `@wraps`, herramientas como Sphinx, help(), o debugging muestran "wrapper" en vez del nombre real de la función.

### 1.3 Decoradores con argumentos (fábrica de decoradores)

El decorador en sí recibe argumentos. Necesitás **tres niveles** de anidación:

```python
from functools import wraps

def retry(max_attempts=3, delay=1.0):              # ← nivel 1: fábrica
    def decorator(func):                            # ← nivel 2: decorador
        @wraps(func)
        def wrapper(*args, **kwargs):               # ← nivel 3: wrapper
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    print(f"Intento {attempt + 1} falló: {e}")
                    time.sleep(delay)
            return None
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2.0)
def scrape_url(url: str) -> str:
    # ...
    pass
```

### 1.4 Decorador de clase

Puede decorar una clase completa, no solo funciones:

```python
def singleton(cls):
    instances = {}
    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class DatabasePool:
    def __init__(self):
        self.connections = []
```

### 1.5 Decorador asíncrono

```python
from functools import wraps

def async_retry(retries: int = 3, backoff: float = 2.0):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(retries):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == retries - 1:
                        raise e
                    wait = backoff ** attempt
                    print(f"Retry {attempt + 1} in {wait}s")
                    await asyncio.sleep(wait)
        return wrapper
    return decorator

@async_retry(retries=3, backoff=1.5)
async def fetch_url(url: str) -> str:
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()
```

---

## 2. 📦 Context managers

📖 **In English:** Context managers handle setup/teardown with the 'with' statement. Implement __enter__ and __exit__, or use @contextmanager from contextlib. Used for file handles, database connections, and locks.


### 2.1 Protocolo **enter** / **exit**

```python
class ManagedSession:
    def __init__(self, url: str):
        self.url = url
        self.session = None

    def __enter__(self):
        self.session = requests.Session()
        print(f"Abriendo sesión: {self.url}")
        return self.session

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.session:
            self.session.close()
        if exc_type:
            print(f"Error: {exc_val}")
        return False                     # False = no suprimir la excepción
```

**Parámetros de `__exit__`:**

| Parámetro | Qué contiene | Si es None |
|:-----------|:-------------|:-----------|
| `exc_type` | Tipo de la excepción (ej: `ValueError`) | No hubo error |
| `exc_val` | Instancia de la excepción | No hubo error |
| `exc_tb` | Traceback | No hubo error |

**Return True** = suprime la excepción (casi nunca querés hacer esto).

### 2.2 @contextmanager

Versión con generador — más corta, mismo resultado:

```python
from contextlib import contextmanager

@contextmanager
def managed_session(url: str):
    session = requests.Session()
    try:
        yield session                    # ← esto se ejecuta dentro del with
    finally:
        session.close()                  # ← esto se ejecuta al salir del with
```

### 2.3 ExitStack — manejar N context managers dinámicamente

```python
from contextlib import ExitStack

def scrape_multiple(urls: list[str]):
    with ExitStack() as stack:
        sessions = [
            stack.enter_context(requests.Session())
            for _ in urls
        ]
        # todas las sesiones se cierran automáticamente al salir del with
```

### 2.4 Context managers asíncronos (**aenter** / **aexit**)

Fundamental para scraping async:

```python
class AsyncDatabasePool:
    async def __aenter__(self):
        self.pool = await create_pool(...)
        return self.pool

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.pool.close()

# Uso:
async with AsyncDatabasePool() as pool:
    await pool.execute("SELECT 1")
```

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def db_pool(dsn: str):
    pool = await create_pool(dsn)
    try:
        yield pool
    finally:
        await pool.close()
```

---

## 3. ⚡ Async/await profundo

📖 **In English:** asyncio enables concurrent I/O-bound code. The event loop schedules coroutines. await suspends execution until the awaited coroutine completes. Use asyncio.gather() for parallel execution.


### 3.1 ¿Qué es el Event Loop?

Es el núcleo de asyncio. Un loop que:

1. Toma una corrutina
2. La ejecuta hasta que encuentra `await` (punto de suspensión)
3. Mientras espera, pasa a otra corrutina
4. Cuando la operación await terminó, vuelve y continúa

```python
import asyncio

async def tarea(nombre: str, demora: float):
    print(f"{nombre}: arrancó")
    await asyncio.sleep(demora)           # ← punto de suspensión
    print(f"{nombre}: terminó")
    return f"resultado de {nombre}"

async def main():
    # Corren en paralelo gracias al event loop
    resultados = await asyncio.gather(
        tarea("A", 2.0),
        tarea("B", 1.0),
        tarea("C", 0.5),
    )
    print(resultados)

asyncio.run(main())                       # ← crea event loop, ejecuta main, cierra
```

**Salida (en ~2 segundos, no ~3.5):**

```
A: arrancó
B: arrancó
C: arrancó
C: terminó
B: terminó
A: terminó
['resultado de A', 'resultado de B', 'resultado de C']
```

### 3.2 asyncio.gather() vs create_task() vs wait()

| Función | Qué hace | Comportamiento |
|:--------|:---------|:---------------|
| `asyncio.gather(*tasks)` | Ejecuta varias awaitables en paralelo | Si una falla, las otras **no** se cancelan (por defecto). Devuelve lista de resultados. |
| `asyncio.create_task(coro)` | Programa una corrutina para ejecución "en background" | No bloquea. Devuelve un `Task` que podés `await` después. |
| `asyncio.wait(tasks, return_when=...)` | Espera a que se cumpla una condición | `FIRST_COMPLETED`, `FIRST_EXCEPTION`, `ALL_COMPLETED`. Devuelve sets de tasks completados/pendientes. |

```python
# gather: paralelo simple
resultados = await asyncio.gather(
    fetch_url("https://api1.com"),
    fetch_url("https://api2.com"),
    fetch_url("https://api3.com"),
    return_exceptions=True               # no cancela las otras si una falla
)

# create_task: background
task = asyncio.create_task(fetch_url("https://api.com"))
hacer_otra_cosa()
resultado = await task                   # esperar a que termine

# wait: cuando necesitás el primero que termine
done, pending = await asyncio.wait(
    [fetch_url(u) for u in urls],
    return_when=asyncio.FIRST_COMPLETED
)
primer_resultado = done.pop().result()
```

### 3.3 asyncio.Semaphore — rate limiting

Sin semáforo, 100 URLs → 100 requests simultáneas. Te banean al toque.

```python
sem = asyncio.Semaphore(10)      # máximo 10 requests simultáneas

async def fetch_with_limit(url: str) -> str:
    async with sem:               # adquirir permiso (espera si hay 10 activos)
        return await fetch_url(url)

async def main():
    tasks = [fetch_with_limit(url) for url in 100_urls]
    resultados = await asyncio.gather(*tasks)
```

### 3.4 asyncio.Queue — producer/consumer

Patrón fundamental para scraping: un producer descubre URLs, N consumers las procesan.

```python
async def producer(queue: asyncio.Queue, urls: list[str]):
    for url in urls:
        await queue.put(url)        # poner URL en la cola
    for _ in range(NUM_CONSUMERS):  # señal de fin para cada consumer
        await queue.put(None)

async def consumer(queue: asyncio.Queue, name: str):
    while True:
        url = await queue.get()
        if url is None:             # señal de fin
            queue.task_done()
            break
        try:
            data = await fetch_url(url)
            await save_to_db(data)
        finally:
            queue.task_done()

async def main():
    queue = asyncio.Queue(maxsize=50)
    producers = [asyncio.create_task(producer(queue, urls))]
    consumers = [asyncio.create_task(consumer(queue, f"C{i}"))
                 for i in range(5)]
    await asyncio.gather(*producers)
    await queue.join()             # esperar a que se procese todo
    for c in consumers:
        c.cancel()                 # cancelar consumers inactivos
```

### 3.5 Timeout y cancelación

```python
try:
    resultado = await asyncio.wait_for(
        fetch_url(url),
        timeout=10.0               # si tarda más → TimeoutError
    )
except asyncio.TimeoutError:
    print(f"Timeout en {url}")
```

```python
task = asyncio.create_task(fetch_url(url))
# ... más código ...
task.cancel()                      # cancelar la tarea
try:
    resultado = await task
except asyncio.CancelledError:
    print("Tarea cancelada")
```

### 3.6 asyncio.to_thread() — código bloqueante en mundo async

A veces necesitás llamar código síncrono (pyodbc, requests) desde async. `to_thread` lo ejecuta en un thread pool sin bloquear el event loop:

```python
def insert_sync(data: dict):         # función síncrona
    with pyodbc.connect(CONN_STR) as conn:
        cursor = conn.cursor()
        cursor.execute("INSERT INTO ...", data)
        conn.commit()

async def scrape_and_save(url: str):
    data = await fetch_url(url)       # async
    await asyncio.to_thread(          # ← ejecuta insert_sync en otro thread
        insert_sync, data
    )
```

---

## 4. ⚡ Concurrencia real

📖 **In English:** Real concurrency patterns: asyncio.Semaphore to limit concurrent tasks, asyncio.Queue for producer/consumer, asyncio.wait for first-completed patterns. The GIL limits CPU-bound threads.


### 4.1 GIL (Global Interpreter Lock)

El GIL es un mutex que protege el acceso a objetos de Python. Solo un thread puede ejecutar bytecode de Python a la vez.

**Implicaciones:**

| Operación | ¿Afecta el GIL? | Solución |
|:-----------|:----------------|:---------|
| I/O de red (HTTP, DB) | ❌ Se libera durante I/O | asyncio o threading |
| I/O de disco | ❌ Se libera durante I/O | asyncio o threading |
| CPU intensiva (parseo, cálculo) | ✅ Se bloquea | multiprocessing |
| Código C extensión (numpy, lxml) | ❌ Puede liberar el GIL | La extensión lo maneja |

### 4.2 Cuándo usar cada uno

```python
# ✅ Scraping (I/O-bound): asyncio
async def scrape_all(urls):
    sem = asyncio.Semaphore(10)
    async with sem:
        async with aiohttp.ClientSession() as session:
            async with session.get(url) as resp:
                return await resp.text()

# ✅ Parseo CPU-bound: multiprocessing
from multiprocessing import Pool

def parse_html(html: str) -> dict:
    soup = BeautifulSoup(html, "lxml")
    # ... parseo pesado ...
    return datos

with Pool(processes=4) as pool:
    resultados = pool.map(parse_html, htmls)    # paralelo real

# ✅ I/O bloqueante sin async (pyodbc): threading
from concurrent.futures import ThreadPoolExecutor

def insertar_lote(lote):
    with pyodbc.connect(CONN_STR) as conn:
        conn.executemany("INSERT INTO ...", lote)

with ThreadPoolExecutor(max_workers=4) as pool:
    pool.map(insertar_lote, lotes)
```

### 4.3 concurrent.futures

Abstracción uniforme para threads y procesos:

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=4) as executor:
    futuros = {executor.submit(scrape_url, url): url for url in urls}
    for futuro in as_completed(futuros):
        url = futuros[futuro]
        try:
            resultado = futuro.result()
            print(f"{url}: OK")
        except Exception as e:
            print(f"{url}: ERROR {e}")
```

### 4.4 Tabla de decisión

| Escenario | Herramienta | GIL |
|:----------|:------------|:----|
| 100 requests HTTP | asyncio (aiohttp) ❤️ | No aplica (I/O) |
| 100 inserts SQL Server | asyncio.to_thread + pyodbc | No aplica (I/O) |
| Parsear 1000 HTML | multiprocessing.Pool | ✅ Lo evita |
| Mezcla: scrape + parsear | asyncio para scrape + ProcessPool para parse | Lo mejor de ambos |
| Servir API web | asyncio (FastAPI) | No aplica (I/O) |

---

## 5. 🔧 Descriptors

📖 **In English:** Descriptors (__get__, __set__, __delete__) control attribute access on classes. Used internally by @property, @classmethod, @staticmethod. Custom descriptors implement validation or computed attributes.


### 5.1 El protocolo

Un descriptor es un objeto que implementa `__get__`, `__set__`, o `__delete__`. Controla **cómo se accede a un atributo** de una clase.

```python
class PositiveNumber:
    def __get__(self, obj, objtype=None):
        return obj.__dict__.get(self.name, 0)

    def __set__(self, obj, value):
        if value < 0:
            raise ValueError("No puede ser negativo")
        obj.__dict__[self.name] = value

    def __set_name__(self, owner, name):
        self.name = name               # ← guarda el nombre del atributo

class Precios:
    precio = PositiveNumber()          # ← descriptor a nivel de clase

p = Precios()
p.precio = 100     # → __set__: valida y guarda
p.precio = -10     # → __set__: raise ValueError
```

### 5.2 ¿Para qué sirve en la práctica?

- **Validación automática** (como arriba): precio, fechas, strings
- **Caché de propiedades**: calcular una vez, cachear el resultado
- **Lazy loading**: cargar atributos costosos solo cuando se accede a ellos
- **Es el mecanismo detrás de** `@property`, `@classmethod`, `@staticmethod`

### 5.3 property() por abajo

```python
@property
def precio(self):
    return self._precio

@precio.setter
def precio(self, value):
    if value < 0:
        raise ValueError(...)
    self._precio = value
```

Es syntactic sugar sobre un descriptor. Saber esto no cambia cómo usás `@property`, pero muestra que entendés cómo funciona Python por debajo.

### 5.4 Lazy property

```python
class LazyProperty:
    def __init__(self, func):
        self.func = func
        self.name = func.__name__

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        value = self.func(obj)
        obj.__dict__[self.name] = value    # cachear en el dict del objeto
        return value

class Analisis:
    @LazyProperty
    def datos_masivos(self):
        print("Calculando... (carísimo)")
        return [i for i in range(10_000_000)]   # se calcula UNA vez

a = Analisis()
a.datos_masivos   # → "Calculando..." (lento)
a.datos_masivos   # → instantáneo (cacheado)
```

---

## 6. 🧬 Metaclases (justo lo necesario)

📖 **In English:** Metaclasses are classes of classes. They control class creation. Used for: ORM models (SQLAlchemy), validation frameworks (Pydantic), and singleton patterns. Powerful but rarely needed.


### 6.1 ¿Qué es una metaclase?

Una metaclase es la **clase de una clase**. Así como un objeto es instancia de una clase, una clase es instancia de una metaclase.

```python
# Toda clase en Python es instancia de type (o de una metaclase)
class MiClase:
    pass

print(type(MiClase))          # → <class 'type'>
print(type(int))              # → <class 'type'>
print(type(type))             # → <class 'type'> (type es su propia metaclase)
```

### 6.2 type() — crear clases dinámicamente

```python
# Esto:
class MiClase(Base):
    atributo = 1
    def metodo(self): ...

# Es equivalente a esto:
MiClase = type('MiClase', (Base,), {
    'atributo': 1,
    'metodo': lambda self: ...
})
```

### 6.3 Una metaclase simple

```python
class MiMeta(type):
    def __new__(mcs, name, bases, namespace):
        print(f"Creando clase: {name}")
        # Podés modificar el namespace antes de crear la clase
        if 'db_table' not in namespace:
            namespace['db_table'] = name.lower()
        return super().__new__(mcs, name, bases, namespace)

class BaseModel(metaclass=MiMeta):
    pass

class Usuario(BaseModel):
    pass

print(Usuario.db_table)       # → "usuario" (asignado automáticamente)
```

### 6.4 Usos reales (muy pocos)

| Librería | Metaclase para... |
|:---------|:------------------|
| **SQLAlchemy** | Registrar modelos en tabla de metadatos |
| **Pydantic** | Generar validadores automáticos desde type hints |
| **Django ORM** | Construir QuerySet methods desde la definición de la clase |

### 6.5 Cuándo NO usarlas

- **Nunca** para lo que se puede resolver con un decorador
- **Nunca** para lo que se puede resolver con herencia
- **Nunca** para lo que se puede resolver con `__init_subclass__`

```python
# Alternativa más simple: __init_subclass__
class BaseModel:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        if 'db_table' not in cls.__dict__:
            cls.db_table = cls.__name__.lower()

class Usuario(BaseModel):
    pass

print(Usuario.db_table)   # → "usuario" (sin metaclase)
```

**Regla de oro:** si no sabés que necesitás una metaclase, **no la necesitás**. Saber que existen alcanza para la entrevista.

---

## 7. 📝 Typing avanzado

📖 **In English:** Advanced typing: Generic[T] for type-safe containers, Protocol for structural subtyping, Literal for specific values, TypedDict for dict shapes, and overload for multiple signatures.


### 7.1 Protocol (duck typing estático)

```python
from typing import Protocol

class Scrapable(Protocol):
    """Cualquier cosa que tenga url y scrape() es Scrapable."""
    url: str
    async def scrape(self) -> dict: ...

class ScraperHTTP:
    url: str
    async def scrape(self) -> dict:
        async with aiohttp.ClientSession() as s:
            async with s.get(self.url) as r:
                return await r.json()

class ScraperPlaywright:
    url: str
    async def scrape(self) -> dict:
        # Implementación con Playwright
        ...

async def ejecutar_scraper(s: Scrapable) -> dict:
    return await s.scrape()

# ✅ Funciona con ambos — no necesitan heredar de una clase común
```

### 7.2 TypedDict — diccionarios con tipado estricto

```python
from typing import TypedDict

class ProductoScraped(TypedDict):
    id: str
    nombre: str
    precio: float
    moneda: str
    fecha_extraccion: str

def validar_producto(data: ProductoScraped) -> bool:
    # mypy sabe que data["precio"] es float
    if data["precio"] < 0:
        return False
    return True
```

### 7.3 Literal — valores exactos

```python
from typing import Literal

def scrape_fuente(
    fuente: Literal["boletin", "precios", "inmuebles"],
    modo: Literal["full", "incremental"] = "full"
) -> list[dict]:
    ...
```

### 7.4 TypeVar — genéricos

```python
from typing import TypeVar, Generic

T = TypeVar('T')           # cualquier tipo
U = TypeVar('U', int, str) # solo int o str

class ColaPrioridad(Generic[T]):
    def __init__(self):
        self.items: list[T] = []

    def push(self, item: T) -> None:
        self.items.append(item)

    def pop(self) -> T:
        return self.items.pop()

# Uso:
cola = ColaPrioridad[int]()    # solo acepta int
cola.push(42)
cola.push("hola")               # ❌ mypy: error de tipo
```

### 7.5 overload — múltiples firmas

```python
from typing import overload

@overload
def parsear(valor: str) -> dict: ...

@overload
def parsear(valor: bytes) -> dict: ...

def parsear(valor):
    if isinstance(valor, bytes):
        valor = valor.decode('utf-8')
    # parsear el string...
    return resultado
```

---

## 8. 📊 Performance profiling

📖 **In English:** Profile before optimizing. Use cProfile for function-level profiling, py-spy for sampling profiler, and time.perf_counter for micro-benchmarks. Measure, identify bottlenecks, then optimize.


### 8.1 cProfile — CPU profiling

Sin adivinar dónde está el cuello de botella:

```bash
python -m cProfile -o perfil.prof run_scraper.py
python -m pstats perfil.prof
```

```python
# O desde código:
import cProfile

profiler = cProfile.Profile()
profiler.enable()
resultado = scrape_all(urls)
profiler.disable()
profiler.dump_stats("perfil.prof")
```

**Qué mirar:**

- `ncalls`: cantidad de llamadas
- `tottime`: tiempo total en la función (sin contar llamadas internas)
- `cumtime`: tiempo total incluyendo llamadas internas
- `percall`: tottime / ncalls

### 8.2 memory_profiler — memoria

```bash
pip install memory_profiler
python -m memory_profiler run_scraper.py
```

```python
@profile                            # ← decora la función que querés medir
def procesar_lote(datos):
    resultados = []
    for item in datos:
        # procesar...
        resultados.append(...)
    return resultados
```

**Útil para:** detectar por qué un container de K8s explota (OOMKilled). Corré con memory_profiler, encontrá la línea que acumula memoria sin liberar.

### 8.3 py-spy — profiling en caliente

Para debuggear un proceso que ya está corriendo (sin modificar código):

```bash
py-spy top -p 12345                    # top en tiempo real (como htop)
py-spy record -o perfil.svg -p 12345   # flamegraph visual
```

**Flamegraph:** mostrás esto en la entrevista y demostrás que debuggeaste problemas reales en producción.

### 8.4 **slots** — ahorrar memoria

Por defecto, cada objeto Python usa un `__dict__` (hash table) para almacenar atributos. Con `__slots__`, los atributos se almacenan en una tupla (mucho más eficiente).

```python
class Producto:
    __slots__ = ('id', 'nombre', 'precio')   # ← fija los atributos permitidos
    def __init__(self, id, nombre, precio):
        self.id = id
        self.nombre = nombre
        self.precio = precio

# ❌ No podés hacer: producto.nuevo_atributo = ...
# ✅ Ahorro de memoria: ~40-60% menos por objeto
```

**¿Cuándo usarlo?** Cuando tenés **millones de objetos** en memoria (datos scrapeados, registros). No lo uses para objetos cotidianos.

### 8.5 Generadores vs listas

```python
# ❌ MAL: materializa toda la lista en memoria
resultados = [procesar(item) for item in 10_000_000_items]

# ✅ BIEN: lazy — solo un item a la vez
resultados = (procesar(item) for item in 10_000_000_items)

# O con yield:
def procesar_lote(items):
    for item in items:
        yield procesar(item)
```

---

## 9. 🏗️ Patrones de diseño en Python

📖 **In English:** Python implements GOF patterns with Pythonic syntax: Singleton via module-level or metaclass, Factory via __init_subclass__, Observer via __call__, Strategy via first-class functions.


### 9.1 Repository — abstraer la base de datos

```python
from abc import ABC, abstractmethod

class ProductoRepository(ABC):
    @abstractmethod
    async def upsert(self, producto: ProductoScraped) -> None: ...

    @abstractmethod
    async def get_last_price(self, product_id: str) -> float: ...

class SqlServerProductoRepository(ProductoRepository):
    def __init__(self, pool):
        self.pool = pool

    async def upsert(self, producto: ProductoScraped) -> None:
        # MERGE específico de SQL Server
        query = """
            MERGE INTO Productos AS tgt
            USING (SELECT ? AS id) AS src ON tgt.id = src.id
            WHEN MATCHED THEN UPDATE SET precio = ?
            WHEN NOT MATCHED THEN INSERT (id, precio) VALUES (?, ?)
        """
        await asyncio.to_thread(self._execute, query, producto)

    async def get_last_price(self, product_id: str) -> float:
        ...

# Uso: el scraper no sabe qué DB hay detrás
repo = SqlServerProductoRepository(pool)
await repo.upsert(producto)
```

### 9.2 Factory — fábrica de scrapers

```python
from abc import ABC, abstractmethod

class Scraper(ABC):
    @abstractmethod
    async def scrape(self) -> list[dict]: ...

class BoletinScraper(Scraper):
    async def scrape(self) -> list[dict]:
        ...

class PreciosScraper(Scraper):
    async def scrape(self) -> list[dict]:
        ...

class ScraperFactory:
    _scrapers = {
        "boletin": BoletinScraper,
        "precios": PreciosScraper,
    }

    @classmethod
    def create(cls, fuente: str) -> Scraper:
        scraper_cls = cls._scrapers.get(fuente)
        if not scraper_cls:
            raise ValueError(f"Fuente desconocida: {fuente}")
        return scraper_cls()
```

### 9.3 Strategy — algoritmos intercambiables

```python
from typing import Protocol

class ParseStrategy(Protocol):
    def parse(self, html: str) -> list[dict]: ...

class BeautifulSoupParser:
    def parse(self, html: str) -> list[dict]:
        soup = BeautifulSoup(html, "html.parser")
        ...

class LxmlParser:
    def parse(self, html: str) -> list[dict]:
        root = lxml.html.fromstring(html)
        ...

class ScraperContext:
    def __init__(self, parser: ParseStrategy):
        self.parser = parser

    async def scrape(self, url: str) -> list[dict]:
        html = await fetch_url(url)
        return self.parser.parse(html)
```

### 9.4 Observer — eventos

```python
from typing import Callable

class EventBus:
    def __init__(self):
        self._handlers: dict[str, list[Callable]] = {}

    def subscribe(self, event: str, handler: Callable):
        self._handlers.setdefault(event, []).append(handler)

    def emit(self, event: str, data: any):
        for handler in self._handlers.get(event, []):
            handler(data)

# Uso: desacoplar scraper de notificaciones
bus = EventBus()
bus.subscribe("scrape.completed", enviar_a_kafka)
bus.subscribe("scrape.error", notificar_slack)

class Scraper:
    async def scrape(self, url: str):
        try:
            data = await self._do_scrape(url)
            bus.emit("scrape.completed", data)
        except Exception as e:
            bus.emit("scrape.error", {"url": url, "error": str(e)})
```

---

## 10. 📦 Serialización avanzada

📖 **In English:** Serialization converts Python objects to portable formats. Use pickle for internal use, JSON for APIs, msgpack for performance, and Pydantic for validated schemas. Be aware of security risks with pickle.


### 10.1 pickle — serializar objetos Python

```python
import pickle

# Guardar estado de scraper (cookies, progreso)
estado = {
    "cookies": {"session_id": "abc123"},
    "ultima_url": "https://ejemplo.com/page=50",
    "procesados": 1234,
}

with open("estado_scraper.pkl", "wb") as f:
    pickle.dump(estado, f)

# Recuperar
with open("estado_scraper.pkl", "rb") as f:
    estado = pickle.load(f)
```

### 10.2 **getstate** / **setstate**

Controlar qué se serializa (útil para no serializar conexiones, sockets, etc.):

```python
class ScraperSession:
    def __init__(self):
        self.session = requests.Session()  # NO se puede picklear
        self.cookies = {}
        self.progreso = 0

    def __getstate__(self):
        state = self.__dict__.copy()
        state.pop('session')               # sacar lo no serializable
        return state

    def __setstate__(self, state):
        self.__dict__.update(state)
        self.session = requests.Session()  # recrear al deserializar
```

### 10.3 JSON con dataclasses

```python
from dataclasses import dataclass, asdict
from datetime import datetime

@dataclass
class Producto:
    id: str
    nombre: str
    precio: float
    fecha: datetime

    def to_json(self) -> str:
        return json.dumps(asdict(self), default=str, indent=2)

    @classmethod
    def from_json(cls, data: str) -> "Producto":
        raw = json.loads(data)
        raw["fecha"] = datetime.fromisoformat(raw["fecha"])
        return cls(**raw)
```

---

## 🎯 En la entrevista

| Pregunta | Respuesta senior |
|:---------|:-----------------|
| ¿Cómo funciona el GIL y cuándo te afecta? | El GIL protege el acceso a objetos de Python. En I/O (scraping, DB) se libera → asyncio funciona. En CPU (parseo, cálculo) bloquea → multiprocessing. |
| ¿asyncio.gather vs create_task? | gather corre todo en paralelo y devuelve resultados. create_task programa en background y podés await después. gather es para "disparar y esperar todo", create_task para "disparar ahora y después ver". |
| ¿Usarías metaclases en producción? | Casi nunca. Prefiero decoradores, **init_subclass**, o herencia. Las metaclases son complejas y confunden al equipo. Solo las uso si estoy escribiendo un framework como SQLAlchemy. |
| ¿Cómo identificarías un memory leak? | memory_profiler para encontrar la función problema. py-spy en caliente si no puedo modificar código. Generalmente es: listas que crecen sin límite, caché sin invalidar, closures que retienen referencias. |
| ¿Cuándo usás Protocol vs ABC? | Protocol para duck typing estático (no necesitás herencia). ABC cuando hay un comportamiento base compartido (con implementación parcial). |

---

> **Resumen:** asyncio + GIL + concurrent.futures 🔴 van a salir en la entrevista. Descriptors y metaclases 🟢 — sabé que existen y para qué sirven, pero si los usás en el código, que sea con mucha justificación. Profiling 🟡 — mostrás que resolviste problemas reales de performance/memoria.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| coroutine | corrutina | async coroutine function |
| event loop | bucle de eventos | asyncio event loop |
| await | esperar | await a coroutine |
| descriptor | descriptor | __get__ / __set__ descriptor protocol |
| metaclass | metaclase | metaclass for class creation |
| generator | generador | yield generator function |
| context manager | administrador de contexto | __enter__ / __exit__ |
| decorator | decorador | @decorator with arguments |
