# 📝 Evaluación 0 — Python Fundamentos (Nivel Senior)

> **Temas:** Estructuras de datos, comprehensions, decoradores, context managers, type hints, OOP, errores comunes
> **Semana:** 1-2
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadedero/Falso (20 pts — 4 pts c/u)

**1.1** En Python, `{}` crea un conjunto (set) vacío.
V / F — Justificación:

**1.2** Los decoradores con `@wraps(f)` del módulo `functools` preservan los metadatos de la función original (`__name__`, `__doc__`).
V / F — Justificación:

**1.3** `TypedDict` de `typing` permite definir diccionarios con tipado estático en los valores, y se valida en runtime.
V / F — Justificación:

**1.4** En Python, los argumentos mutables por defecto (ej: `def f(x=[])`) se evalúan una sola vez cuando se define la función, no cada vez que se llama.
V / F — Justificación:

**1.5** `Protocol` de `typing` permite definir interfaces implícitas (duck typing estático), donde cualquier clase que tenga los métodos definidos implementa el protocolo sin necesidad de herencia explícita.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la diferencia entre `__str__` y `__repr__` en una clase Python?

- a) No hay diferencia, son sinónimos
- b) `__str__` es para el usuario final (informal, legible), `__repr__` es para el desarrollador (precisa, unambiguous)
- c) `__repr__` es para strings, `__str__` para números
- d) `__str__` se hereda de object, `__repr__` no

**2.2** ¿Qué problema resuelve el uso de `@contextmanager` del módulo `contextlib`?

- a) Permite crear context managers sin escribir una clase con `__enter__` y `__exit__`
- b) Hace que cualquier función sea un context manager automáticamente
- c) Previene memory leaks en loops
- d) Acelera la ejecución de bloques with

**2.3** ¿Cuál de estas opciones NO es una forma correcta de hacer una copia profunda de una lista anidada?

- a) `import copy; copy.deepcopy(lista)`
- b) `[item[:] for item in lista]` (para listas de listas)
- c) `lista[:]`
- d) `import json; json.loads(json.dumps(lista))`

**2.4** ¿Qué imprime este código?

```python
def crear_funciones():
    funciones = []
    for i in range(3):
        funciones.append(lambda: i)
    return funciones

for f in crear_funciones():
    print(f())
```

- a) 0 1 2
- b) 2 2 2
- c) 0 0 0
- d) 1 2 3

---

## 3. Completar código (25 pts)

**3.1 (8 pts)** Escribí un decorador `@retry` que reintente una función hasta 3 veces si lanza una excepción, esperando 1 segundo entre intentos.

```python
from functools import wraps
import time

def retry(max_attempts=3, delay=1):
    # Completar
    ...
```

**3.2 (8 pts)** Escribí un context manager `Timer` que mida el tiempo de ejecución de un bloque y lo loguee.

```python
import time
import logging

class Timer:
    # Completar: __enter__, __exit__
    ...
```

**3.3 (9 pts)** Escribí una función genérica `group_by` que agrupe una lista de objetos por una key extraída con una función.

```python
from typing import List, Dict, Callable, TypeVar

T = TypeVar('T')

def group_by(items: List[T], key_fn: Callable[[T], str]) -> Dict[str, List[T]]:
    # Completar
    ...
```

---

## 4. Pregunta conceptual (20 pts)

**"Explicá la diferencia entre herencia y composición en POO. Dá un ejemplo concreto en un scraper donde la composición sea mejor que la herencia. ¿Cuándo usarías cada una como Senior?"**

---

## 5. Debugging — Errores comunes (15 pts)

Cada fragmento tiene UN error. Identificalo y corregilo.

**5.1 (5 pts)**

```python
def add_item(item, lista=[]):
    lista.append(item)
    return lista

print(add_item(1))  # [1]
print(add_item(2))  # espero [2], obtengo [1, 2]
```

Error: ___
Corrección:___

**5.2 (5 pts)**

```python
squares = []
for i in range(5):
    squares.append(i * i)
print(squares)  # espero [0, 1, 4, 9, 16]
```

Error: ___(no hay error sintáctico, ¿cuál es el problema de estilo/performance?)
Corrección:___

**5.3 (5 pts)**

```python
d = {"a": 1, "b": 2, "c": 3}
for key in d:
    d[key] = d[key] * 2
print(d)
```

Error: ___(no hay error, pero ¿qué problema potencial hay?)
Corrección:___

---

## 6. Clave de respuestas

### 1. V/F

**1.1:** **Falso.** `{}` crea un diccionario vacío. `set()` crea un conjunto vacío. `{1, 2, 3}` crea un set con elementos.

**1.2:** **Verdadero.** `@wraps(f)` copia `__name__`, `__doc__`, `__module__`, `__qualname__`, `__annotations__`, y `__dict__` de la función original al wrapper. Sin `@wraps`, el decorador reemplaza la metadata de la función.

**1.3:** **Falso.** `TypedDict` solo es chequeado por type checkers estáticos (mypy, pyright). En runtime, es un `dict` normal sin validación. No hay validación automática de tipos en runtime.

**1.4:** **Verdadero.** Los argumentos mutables por defecto se evalúan UNA VEZ en la definición, no cada llamada. Por eso `def f(x=[])` acumula elementos entre llamadas. Es el error clásico de Python.

**1.5:** **Verdadero.** `Protocol` permite duck typing estático. Si una clase tiene los métodos definidos en el Protocol, la implementa automáticamente sin necesidad de `extends` o `implements`. Es el corazón del tipado estructural de Python.

### 2. Multiple Choice

**2.1:** **b.** `__str__` es para `print()` y `str()` (legible para humanos). `__repr__` es para debugging y debe ser precisa, idealmente suficiente para recrear el objeto. Por defecto, `__str__` llama a `__repr__`.

**2.2:** **a.** `@contextmanager` decorator convierte un generador en un context manager. El `yield` separa `__enter__` (antes) de `__exit__` (después). Menos boilerplate que escribir una clase.

**2.3:** **c.** `lista[:]` hace una shallow copy (solo el primer nivel). Las sublistas siguen siendo referencias al mismo objeto. Para deep copy se necesita `copy.deepcopy()`.

**2.4:** **b.** Todas las funciones lambda capturan la variable `i` por referencia (late binding), no por valor. Cuando se ejecutan (después del loop), `i` vale 2. Solución: `lambda i=i: i`.

### 3. Código

**3.1 Decorador @retry:**

```python
def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    time.sleep(delay)
            return wrapper
    return decorator
```

**3.2 Context manager Timer:**

```python
class Timer:
    def __enter__(self):
        self.start = time.time()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.time() - self.start
        logging.info(f"Took {elapsed:.3f}s")
        return False  # no suprimir excepciones
```

**3.3 Función group_by:**

```python
def group_by(items: List[T], key_fn: Callable[[T], str]) -> Dict[str, List[T]]:
    result: Dict[str, List[T]] = {}
    for item in items:
        key = key_fn(item)
        if key not in result:
            result[key] = []
        result[key].append(item)
    return result
```

### 4. Conceptual

**Herencia:** "es un" — `class ScraperML(ScraperBase)`. Crea acoplamiento fuerte entre padre e hijo. Difícil de cambiar sin romper subclases. Útil cuando hay comportamiento compartido con variaciones puntuales.

**Composición:** "tiene un" — `class Scraper: self.http = HTTPClient(); self.parser = Parser()`. Bajo acoplamiento, fácil de cambiar y testear.

**Para un scraper:** Composición gana. El scraper tiene un cliente HTTP, un validador, un repository. Podés cambiar cualquier componente independientemente. Herencia sería forzar una jerarquía que no existe naturalmente.

### 5. Debugging

**5.1:** Mutable default argument. La lista `[]` se crea una vez y se acumula entre llamadas. Corrección: `def add_item(item, lista=None): if lista is None: lista = []`

**5.2:** Estilo/performance: el loop manual con `append` es más lento y verboso que una comprehension. Corrección: `squares = [i * i for i in range(5)]`

**5.3:** Modificar un diccionario mientras se itera sobre él puede causar `RuntimeError: dictionary changed size during iteration`. Si solo modificás valores (no keys) no falla, pero es mala práctica. Corrección: iterar sobre `list(d.keys())` o usar `d.items()`.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F justificado | 20 | /20 |
| 2. Multiple Choice | 20 | /20 |
| 3. Completar código | 25 | /25 |
| 4. Conceptual | 20 | /20 |
| 5. Debugging | 15 | /15 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer the following questions in English: What is the difference between a list and a tuple in Python? When would you use a dictionary instead of a list? Explain how Python handles mutable vs immutable types.
