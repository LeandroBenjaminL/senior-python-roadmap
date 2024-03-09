# 🐍  Fundamentos — Python para la entrevista

> Lo que necesitás tener clarísimo para el miércoles.
> Todo explicado como si no supieras nada — cada concepto, cada syntax, cada
> trampa que te pueden poner.
>
> Si algo de esto está en tus proyectos, tiene ALTÍSIMA chance de salir.

---

## 📖  Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Variables y asignación | Cómo funciona una variable, tipos dinámicos |
| 2 | Tipos de datos básicos | `int`, `float`, `str`, `bool`, `None` |
| 3 | Strings | Slicing, métodos, f-strings, formato |
| 4 | Listas | Indexación, slicing, métodos, ordenar |
| 5 | Tuplas | Inmutables, cuándo usarlas |
| 6 | Diccionarios | Clave→valor, métodos, iteración |
| 7 | Sets | Únicos, operaciones de conjunto |
| 8 | Mutabilidad | Qué es mutable, qué no, y por qué importa |
| 9 | Operadores y truthiness | `is` vs `==`, `in`, qué es "falso" |
| 10 | Control de flujo | `if`, `for`, `while`, `break`, `continue`, `else` |
| 11 | Funciones | Definición, parámetros, `*args`/`**kwargs`, lambda, scope |
| 12 | Clases y POO | `__init__`, `self`, herencia, decoradores |
| 13 | Módulos e imports | Cómo funciona `import`, `__name__`, `__init__.py` |
| 14 | Manejo de errores | `try/except/else/finally`, `raise`, `assert`, jerarquía |
| 15 | List comprehensions | Sintaxis, filtros, dict/set comprehension, generadores |
| 16 | Type hints | `Optional`, `List`, `Dict`, `Union`, `Callable` |
| 17 | Preguntas trampa | Mutable defaults, `is` vs `==`, cierres |
| 18 | Cheatsheet rápido | Una página para repasar |

---

## 1. 📦  Variables y asignación

📖 **In English:** A variable is a name that refers to a value in memory. Python is dynamically typed — the same variable can hold different types at different times.


### 1.1  ¿Qué es una variable?

Una **variable** es un nombre que le ponés a un **valor** que está en la memoria.

```python
nombre = "Leandro"
#   ↑       ↑
#   │       └── valor (el dato en memoria)
#   └── nombre de la variable
```

Cuando Python ve `nombre = "Leandro"`:

1. Crea el string `"Leandro"` en memoria
2. Le pone una etiqueta que dice `nombre`
3. Ahora cada vez que escribís `nombre`, Python busca la etiqueta y te da el valor

**Importante:** la variable no "contiene" el valor, es una **referencia** al
valor. Como un acceso directo en el escritorio.

### 1.2  Tipado dinámico

Python no te obliga a declarar el tipo de una variable:

```python
x = 5           # x es un entero
x = "hola"      # ahora x es un string (cambió de tipo)
x = [1, 2, 3]   # ahora x es una lista
```

Esto se llama **tipado dinámico**: el tipo lo determina el VALOR, no la variable.

**Esto NO existe en Python:**

```python
int x = 5       # ❌ Esto es Java/C, no Python
x = "hola"      # ❌ En Java esto daría error de tipo
```

### 1.3  Reglas de nombres

| Válido                     | No válido                        |
|:---------------------------|:---------------------------------|
| `nombre`                   | `1nombre` (empieza con número)   |
| `nombre_completo`          | `nombre-completo` (tiene guión)  |
| `nombreCompleto`           | `class` (palabra reservada)      |
| `_nombre`                  | `nombre completo` (tiene espacio)|
| `nombre1`                  | `$nombre` (caracteres especiales)|

**Convención:** usá `snake_case` para variables y funciones (todo minúsculas,
separado por guión bajo). Es lo que usa Python y lo que esperan ver.

---

## 2. 🔢  Tipos de datos básicos

📖 **In English:** Python's basic types: int, float, str, bool, NoneType. Everything in Python is an object, including basic types. Use type() to check the type of any value.


Python tiene 4 tipos básicos inmutables y 3 colecciones mutables.

### 2.1  Inmutables (no se pueden cambiar después de creados)

```python
entero = 42             # int        → números enteros
decimal = 3.14           # float      → números con coma
texto = "hola"           # str        → texto
logico = True            # bool       → True o False
nada = None              # NoneType   → ausencia de valor
```

| Tipo         | Ejemplo               | ¿Qué guarda?                         | ¿Mutable? |
|:-------------|:----------------------|:--------------------------------------|:----------|
| `int`        | `42`, `-5`, `1_000_000`| Números enteros                       | ❌ No     |
| `float`      | `3.14`, `-0.5`, `1e6` | Números decimales (punto flotante)    | ❌ No     |
| `str`        | `"hola"`, `'abc'`     | Texto (cadena de caracteres)          | ❌ No     |
| `bool`       | `True`, `False`       | Verdadero o falso                      | ❌ No     |
| `NoneType`   | `None`                | "Nada" / ausencia de valor            | ❌ No     |

**¿Qué significa "inmutable"?** Que una vez creado el valor, no podés cambiarlo.
`"hola"` siempre va a ser `"hola"`. Si hacés `texto.upper()`, no modificás
`"hola"` — creás un NUEVO string `"HOLA"`.

### 2.2  Mutables (se pueden modificar)

```python
lista = [1, 2, 3]         # list   → ordenada, indexada, modificable
diccionario = {"a": 1}    # dict   → clave → valor
conjunto = {1, 2, 3}      # set    → única, SIN orden
```

Estos los vemos en detalle en las secciones 4, 6 y 7.

### 2.3  type() — preguntarle a Python qué es algo

```python
type(42)                  # → <class 'int'>
type("hola")              # → <class 'str'>
type([1, 2])              # → <class 'list'>
```

Sirve para debuggear y para preguntas de entrevista.

---

## 3. 🧵  Strings en detalle

📖 **In English:** Strings are immutable sequences of characters. Key operations: slicing [start:end:step], f-strings for formatting, .split() and .join() for text processing.


### 3.1  Crear strings

```python
texto1 = "Hola mundo"           # con comillas dobles
texto2 = 'Hola mundo'           # con comillas simples
texto3 = """Hola
mundo"""                        # triples → multilínea
```

Son equivalentes. Usá dobles por convención, a menos que el texto contenga
dobles (ahí usá simples).

### 3.2  Indexación

Cada caracter tiene una **posición** (índice). Arranca en 0.

```python
texto = "Python"
#       012345     ← índices positivos
#       654321-    ← índices negativos
```

```python
texto[0]    # → "P"    (primer caracter)
texto[1]    # → "y"    (segundo)
texto[-1]   # → "n"    (último, cuenta desde el final)
texto[-2]   # → "o"    (anteúltimo)
```

### 3.3  Slicing — cortar strings

```python
texto = "Python"

texto[0:3]     # → "Pyt"     (del índice 0 al 3, SIN incluir el 3)
texto[:3]      # → "Pyt"     (desde el principio hasta el 3)
texto[3:]      # → "hon"     (desde el 3 hasta el final)
texto[-3:]     # → "hon"     (últimos 3 caracteres)
texto[::2]     # → "Pto"     (cada 2 caracteres, de a saltos)
texto[::-1]    # → "nohtyP"  (al revés — truco de entrevista)
```

**Regla:** `string[inicio:fin:paso]`

| Parte   | Qué significa         | Por defecto |
|:--------|:----------------------|:------------|
| `inicio`| desde dónde arrancás  | 0           |
| `fin`   | hasta dónde (sin incluir)| final    |
| `paso`  | de a cuántos saltos   | 1           |

### 3.4  Métodos de string — los que importan

```python
texto = "  Hola Mundo  "

texto.lower()                # → "  hola mundo  "
texto.upper()                # → "  HOLA MUNDO  "
texto.strip()                # → "Hola Mundo"    (saca espacios adelante/atrás)
texto.replace("Mundo", "Python")  # → "  Hola Python  "
texto.split()                # → ["Hola", "Mundo"]   (divide por espacios)
texto.split(",")             # → divide por comas
", ".join(["a", "b", "c"])  # → "a, b, c"        (une una lista)
"hola" in texto              # → True             (preguntar si contiene)
len(texto)                   # → 14               (cantidad de caracteres)
```

**Métodos que devuelven NUEVO string** — recordá que los strings son
inmutables. `texto.upper()` no cambia `texto`, crea uno nuevo.

### 3.5  f-strings — la forma moderna de formatear

```python
nombre = "Leandro"
edad = 30

# Antiguo (no usarlo):
"Me llamo %s y tengo %d años" % (nombre, edad)

# Moderno pero no tanto:
"Me llamo {} y tengo {} años".format(nombre, edad)

# ✅ LA POSTA — f-strings:
f"Me llamo {nombre} y tengo {edad} años"
# → "Me llamo Leandro y tengo 30 años"
```

Con f-strings podés poner **cualquier expresión** adentro de `{}`:

```python
f"El doble de 10 es {10 * 2}"            # → "El doble de 10 es 20"
f"Mayúscula: {nombre.upper()}"           # → "Mayúscula: LEANDRO"
f"Edad bool: {edad > 18}"               # → "Edad bool: True"
```

---

## 4. 📋  Listas

📖 **In English:** Lists are mutable, ordered sequences. They support indexing, slicing, appending, extending, and sorting. List comprehensions provide concise creation syntax.


### 4.1  ¿Qué es una lista?

Una **lista** es una colección **ordenada**, **indexada** y **modificable** de
elementos. Podés mezclar tipos (aunque no se recomienda).

```python
lista_vacia = []
numeros = [1, 2, 3, 4, 5]
mezclada = [1, "hola", True, None, 3.14]        # válido pero raro
datos = [{"nombre": "Leandro"}, {"nombre": "Ana"}]  # lista de dicts (COMÚN)
```

### 4.2  Indexación y slicing (igual que strings)

```python
nums = [10, 20, 30, 40, 50]

nums[0]         # → 10
nums[-1]        # → 50
nums[1:3]       # → [20, 30]
nums[:3]        # → [10, 20, 30]
nums[::2]       # → [10, 30, 50]
```

### 4.3  Modificar listas

```python
nums = [1, 2, 3]

nums[0] = 99           # → [99, 2, 3]       — cambiar un elemento
nums.append(4)         # → [99, 2, 3, 4]    — agregar al final
nums.insert(1, 88)     # → [99, 88, 2, 3, 4] — insertar en posición
nums.remove(2)         # → [99, 88, 3, 4]   — borrar por VALOR (primero que encuentre)
nums.pop()             # → 4 (y la lista queda [99, 88, 3])
nums.pop(0)            # → 99 (y la lista queda [88, 3])
nums.extend([1, 2])    # → [88, 3, 1, 2]    — agrega todos los elementos de otra lista
```

### 4.4  Ordenar listas

```python
nums = [3, 1, 4, 1, 5]

nums.sort()             # → ordena la lista IN SITU (nums cambia)
sorted(nums)            # → devuelve NUEVA lista ordenada (nums no cambia)

nums.sort(reverse=True) # → descendente
sorted(nums, reverse=True)

# Con key (orden personalizado)
datos = [{"nombre": "Ana", "edad": 25}, {"nombre": "Leo", "edad": 30}]
sorted(datos, key=lambda x: x["edad"])   # ordenar por edad
```

**Diferencia clave:**

| Función       | Modifica la lista original | Devuelve nueva lista |
|:--------------|:---------------------------|:---------------------|
| `lista.sort()`| ✅  Sí                     | ❌  `None`            |
| `sorted(lista)`| ❌  No                   | ✅  Sí                |

### 4.5  Otras operaciones

```python
nums = [1, 2, 3, 2]

len(nums)               # → 4              — cantidad de elementos
2 in nums               # → True           — existe?
nums.count(2)           # → 2              — cuántas veces aparece
nums.index(2)           # → 1              — posición del primer 2

a = [1, 2]
b = [3, 4]
a + b                   # → [1, 2, 3, 4]   — concatenar
a * 3                   # → [1, 2, 1, 2, 1, 2] — repetir
```

---

## 5. 🎯  Tuplas

📖 **In English:** Tuples are immutable sequences. Use them for fixed collections that should not change. They can be used as dictionary keys, unlike lists.


### 5.1  ¿Qué es una tupla?

Una **tupla** es como una lista pero **inmutable** — no se puede modificar
después de creada.

```python
tupla_vacia = ()
coordenadas = (10, 20)
una_tupla = (42,)           # coma final, sino es un entero
sin_parentesis = 10, 20     # también es tupla
```

### 5.2  ¿Por qué existe? ¿Cuándo usarla?

| Lista `[]`                     | Tupla `()`                      |
|:--------------------------------|:---------------------------------|
| Mutable — podés `append()`      | Inmutable — no se puede cambiar  |
| Más pesada (más métodos)        | Más liviana (menos métodos)       |
| Para datos variables            | Para datos fijos                  |

**Usos comunes de tuplas:**

```python
# 1. Coordenadas / pares fijos
punto = (latitud, longitud)

# 2. Días de la semana (no cambian)
DIAS = ("lun", "mar", "mie", "jue", "vie", "sab", "dom")

# 3. Claves de diccionario (las listas no pueden ser claves)
dic = {(10, 20): "punto A"}      # ✅
dic = {[10, 20]: "punto A"}      # ❌ TypeError

# 4. Retorno múltiple de funciones
def min_max(lista):
    return min(lista), max(lista)

resultado = min_max([1, 5, 3, 9])    # (1, 9)
minimo, maximo = min_max([1, 5, 3, 9])  # unpacking: minimo=1, maximo=9
```

### 5.3  Unpacking — desempaquetar

```python
persona = ("Leandro", 30, "Buenos Aires")
nombre, edad, ciudad = persona    # nombre="Leandro", edad=30, ciudad="Buenos Aires"

# También sirve con listas
nombre, edad, ciudad = ["Ana", 25, "Córdoba"]

# Y con cualquier iterable
a, b, c = "ABC"     # a="A", b="B", c="C"
```

---

## 6. 📚  Diccionarios

📖 **In English:** Dictionaries store key-value pairs with O(1) lookup. Keys must be hashable (immutable). Use .get() for safe access and dict comprehensions for concise creation.


### 6.1  ¿Qué es un diccionario?

Colección de pares **clave → valor**. La clave es única y debe ser inmutable.
El valor puede ser cualquier cosa.

```python
vacio = {}
edades = {"Leandro": 30, "Ana": 25}
mixto = {
    "nombre": "Leandro",
    "edad": 30,
    "skills": ["Python", "SQL"],       # los valores pueden ser listas
    "datos": {"peso": 75, "altura": 1.80}  # o incluso otros dicts
}
```

### 6.2  Acceder y modificar

```python
persona = {"nombre": "Leandro", "edad": 30}

persona["nombre"]           # → "Leandro"      — acceder
persona["edad"] = 31        # → cambia el valor
persona["email"] = "le@mail.com"  # → agrega nueva clave

# OJO: si la clave NO existe:
persona["pais"]             # ❌ KeyError!

# Para evitar el error:
persona.get("pais")         # → None           — devuelve None si no existe
persona.get("pais", "AR")   # → "AR"           — devuelve default si no existe
```

### 6.3  Métodos importantes

```python
datos = {"a": 1, "b": 2, "c": 3}

datos.keys()                # → dict_keys(["a", "b", "c"])
datos.values()              # → dict_values([1, 2, 3])
datos.items()               # → dict_items([("a", 1), ("b", 2), ("c", 3)])

# Iterar:
for clave in datos:                     # recorre claves
    print(clave, datos[clave])

for clave, valor in datos.items():      # recorre pares (MÁS COMÚN)
    print(clave, valor)

# Verificar existencia:
"a" in datos                # → True
"z" in datos                # → False

# Obtener y borrar:
datos.pop("a")              # → 1 (y borra la clave "a")
datos.pop("z", None)        # → None (no explota si no existe)
```

### 6.4  El patrón que más vas a usar en scraping

```python
# Datos extraídos de un HTML → lista de dicts
resultados = [
    {"nombre": "Juan", "documento": "DNI 123"},
    {"nombre": "Ana",  "documento": "DNI 456"},
]

# Filtrar
mayores = [d for d in resultados if d["edad"] > 18]

# Sumar un campo
sum(d["edad"] for d in resultados if "edad" in d)

# Agrupar por clave
from collections import defaultdict
por_ciudad = defaultdict(list)
for p in personas:
    por_ciudad[p["ciudad"]].append(p)
```

---

## 7. 🔷  Sets (conjuntos)

📖 **In English:** Sets store unique, unordered elements. Operations: union, intersection, difference, symmetric difference. Useful for deduplication and membership testing.


### 7.1  ¿Qué es un set?

Colección **no ordenada** de elementos **únicos** (no se repiten).

```python
vacio = set()           # NO vacio = {} — eso es un dict
numeros = {1, 2, 3, 2, 1}    # → {1, 2, 3}  (los duplicados se eliminan)
```

### 7.2  Operaciones de conjunto

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

a | b        # → {1, 2, 3, 4, 5, 6}   — unión
a & b        # → {3, 4}                — intersección
a - b        # → {1, 2}                — diferencia (está en a pero no en b)
a ^ b        # → {1, 2, 5, 6}          — diferencia simétrica
```

### 7.3  ¿Para qué sirven en la práctica?

```python
# 1. Eliminar duplicados de una lista
nums = [1, 2, 2, 3, 3, 3]
unicos = list(set(nums))      # → [1, 2, 3] (pierde orden original)

# 2. Verificar pertenencia rápido (O(1) vs O(n) de lista)
usuarios_procesados = set()
if user_id not in usuarios_procesados:
    procesar(user_id)
    usuarios_procesados.add(user_id)
```

---

## 8. 🧬  Mutabilidad — el concepto MÁS IMPORTANTE

📖 **In English:** Mutability determines whether an object can change after creation. Mutable: list, dict, set. Immutable: int, str, tuple. This affects aliasing and function arguments.


### 8.1  ¿Qué es mutable?

**Mutable** = se puede cambiar después de creado.
**Inmutable** = no se puede cambiar, cada "cambio" crea un nuevo objeto.

```python
# INMUTABLE: int, float, str, bool, tuple
x = 10
x = x + 5          # no "cambió" el 10, creó un NUEVO 15

texto = "hola"
texto.upper()      # crea "HOLA", pero "hola" sigue siendo "hola"
texto = texto.upper()  # recién acá la variable apunta al nuevo string

# MUTABLE: list, dict, set
nums = [1, 2, 3]
nums.append(4)     # la MISMA lista se modificó (no se creó una nueva)
```

### 8.2  Por qué importa — aliasing

```python
# INMUTABLE: cada variable es independiente
a = 10
b = a               # b apunta al MISMO 10
b = 20              # b ahora apunta a un NUEVO 20
print(a)            # → 10  (no se tocó)

# MUTABLE: las variables comparten referencia
a = [1, 2, 3]
b = a               # b apunta a la MISMA lista
b.append(4)         # modifica la lista
print(a)            # → [1, 2, 3, 4]  (se modificó a través de b!)
```

### 8.3  Cómo copiar listas

```python
original = [1, 2, 3]

# MAL:
copia = original            # no es una copia, es la MISMA lista
copia.append(4)             # modifica original también!

# BIEN — shallow copy (copia superficial):
copia = original.copy()     # ✅
copia = list(original)      # ✅
copia = original[:]          # ✅

# BIEN — deep copy (copia profunda, para listas anidadas):
import copy
copia = copy.deepcopy(original)
```

**Shallow vs Deep:**

```python
lista = [[1, 2], [3, 4]]
copia = lista.copy()        # copia la lista de afuera, pero las de adentro son las mismas

copia[0].append(99)
print(lista)                # → [[1, 2, 99], [3, 4]]  ← se modificó la original!

# Deep copy soluciona eso:
copia = copy.deepcopy(lista)
```

---

## 9. 🔍  Operadores y truthiness

📖 **In English:** Python truthiness: False, None, 0, empty sequences are falsy. 'is' checks identity, '==' checks equality. 'in' checks membership.


### 9.1  `is` vs `==`

Esta es **la pregunta trampa más común** después de los mutable defaults.

```python
a = [1, 2, 3]
b = [1, 2, 3]

a == b          # → True   (los valores son iguales)
a is b          # → False  (NO son el mismo objeto en memoria)

c = a
c is a          # → True   (SON el mismo objeto)
c == a          # → True   (obviamente)
```

| Operador | Compara           | Ejemplo         |
|:---------|:------------------|:----------------|
| `==`     | **Valor** (contenido) | `[1,2] == [1,2]` → True |
| `is`     | **Identidad** (mismo objeto) | `[1,2] is [1,2]` → False |

**Regla práctica:** usá `==` siempre. Usá `is` solo para comparar con `None`:

```python
if variable is None:     # ✅ correcto
if variable == None:     # ❌ funciona pero no es la convención
```

### 9.2  `in` — pertenencia

```python
"ana" in ["ana", "juan"]            # → True
"z" in "hola mundo"                 # → False
"edad" in {"nombre": "L", "edad": 30}  # → True (pregunta por clave)
```

### 9.3  Truthiness — ¿qué es "verdadero"?

En Python, **todo valor** es inherentemente verdadero o falso. No solo `True` y
`False`.

**Falso (falsy)** — todo lo que está "vacío" o es "cero":

```python
bool(False)     # → False
bool(None)      # → False
bool(0)         # → False
bool(0.0)       # → False
bool("")        # → False (string vacío)
bool([])        # → False (lista vacía)
bool({})        # → False (dict vacío)
bool(set())     # → False (set vacío)
```

**Verdadero (truthy)** — todo lo demás:

```python
bool(True)      # → True
bool(1)         # → True
bool(-1)        # → True
bool("hola")    # → True
bool([0])       # → True (lista con un elemento)
bool({1: 2})    # → True (dict con una clave)
```

**Esto se usa TODO el tiempo:**

```python
# En vez de:
if len(lista) > 0:     # feo
if lista:               # ✅ lindo — si la lista tiene elementos

# En vez de:
if texto != "":         # feo
if texto:               # ✅ lindo — si el string no está vacío

# En vez de:
if resultado is not None:   # a veces necesario
if resultado:               # si None es el único valor "falso" que puede tener
```

### 9.4  Operadores de comparación encadenados

```python
# Esto funciona en Python (y no en la mayoría de lenguajes):
if 18 <= edad < 65:
    print("Adulto activo")

# Es equivalente a:
if 18 <= edad and edad < 65:
    print("Adulto activo")
```

---

## 10. 🔄  Control de flujo

📖 **In English:** Python control flow: if/elif/else for branching, for/in for iteration, while for loops. break exits early, continue skips to next iteration.


### 10.1  `if` / `elif` / `else`

```python
edad = 30

if edad < 18:
    print("Menor")
elif edad < 65:
    print("Adulto")
else:
    print("Jubilado")
```

**No hay `switch`/`case` en Python.** Usá `if/elif/elif/else`.

### 10.2  `for` — el bucle principal

```python
# Iterar una lista
for nombre in ["Ana", "Juan", "Pedro"]:
    print(nombre)

# Iterar un rango de números
for i in range(5):           # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 5):        # 2, 3, 4
    print(i)

for i in range(0, 10, 2):    # 0, 2, 4, 6, 8 (de a 2)
    print(i)
```

**`range()`** crea una secuencia de números sin ocupar memoria:

```python
range(inicio, fin, paso)   # fin NO se incluye
```

### 10.3  `enumerate()` — tener índice y valor

```python
nombres = ["Ana", "Juan", "Pedro"]

# Forma fea:
for i in range(len(nombres)):
    print(i, nombres[i])

# Forma linda:
for i, nombre in enumerate(nombres):
    print(i, nombre)

# Forma linda + arrancar desde 1:
for i, nombre in enumerate(nombres, start=1):
    print(i, nombre)
```

### 10.4  `while` — bucle condicional

```python
contador = 0
while contador < 5:
    print(contador)
    contador += 1        # ¡no olvidar! si no, loop infinito
```

**Cuidado:** si la condición nunca se vuelve falsa, el loop no termina nunca.
Siempre asegurate de modificar algo dentro del while que eventualmente lo
detenga.

### 10.5  `break`, `continue`, `else` (en bucles)

```python
# break — salir del bucle antes de tiempo
for num in range(10):
    if num == 5:
        break            # sale del for cuando num es 5
    print(num)           # imprime 0, 1, 2, 3, 4

# continue — saltar a la siguiente iteración
for num in range(5):
    if num == 2:
        continue         # se salta el print del 2
    print(num)           # imprime 0, 1, 3, 4

# else en bucles — se ejecuta SOLO si NO hubo break
for num in range(5):
    if num == 10:
        break
else:
    print("No se encontró")   # → se ejecuta porque nunca hubo break
```

---

## 11. 🏗️  Funciones

📖 **In English:** Functions are first-class objects. Define with def, accept *args and **kwargs. Lambda for anonymous functions. Variable scope follows the LEGB rule.


### 11.1  Definición básica

```python
def saludar(nombre: str, saludo: str = "Hola") -> str:
    """Retorna un saludo personalizado."""
    return f"{saludo}, {nombre}!"
```

| Parte                      | Significado                                     |
|:---------------------------|:------------------------------------------------|
| `def`                      | Palabra clave: "estoy definiendo una función"   |
| `saludar`                  | Nombre de la función                            |
| `(nombre: str, ...)`        | Parámetros (lo que recibe) + type hints         |
| `= "Hola"`                 | Valor por defecto (si no se pasa, usa este)     |
| `-> str`                   | Type hint del valor que devuelve                |
| `"""..."""`                | Docstring — documentación de la función         |
| `return ...`               | Lo que devuelve (si no hay return → devuelve `None`) |

### 11.2  Parámetros — orden

```python
def ejemplo(posicional, por_defecto=5, *args, solo_clave=None, **kwargs):
    pass

# Llamadas válidas:
ejemplo(1)                          # posicional=1
ejemplo(1, 2)                       # posicional=1, por_defecto=2
ejemplo(1, 2, 3, 4, 5)             # args = (3, 4, 5)
ejemplo(1, solo_clave="hola")       # solo_clave="hola"
ejemplo(1, x=10, y=20)             # kwargs = {"x": 10, "y": 20}
```

**Orden de parámetros (obligatorio):**

```
1. Posicionales (normales)
2. Con valor por defecto
3. *args (posicionales variables)
4. Solo-clave (keyword-only)
5. **kwargs (clave-valor variables)
```

### 11.3  `*args` — argumentos posicionales variables

```python
def sumar_todo(*args):
    """Suma todos los números que le pasen."""
    return sum(args)

sumar_todo(1, 2, 3)          # → 6
sumar_todo(10, 20)           # → 30
```

**`*args`** junta todos los argumentos posicionales adicionales en una **tupla**.
El nombre `args` es convención, podría ser cualquier cosa. Lo importante es el
asterisco `*`.

### 11.4  `**kwargs` — argumentos con nombre variables

```python
def mostrar_datos(**kwargs):
    """Muestra pares clave=valor."""
    for clave, valor in kwargs.items():
        print(f"{clave}: {valor}")

mostrar_datos(nombre="Leandro", edad=30)
# → nombre: Leandro
# → edad: 30
```

**`**kwargs`** junta todos los argumentos con nombre extra en un **diccionario**.

### 11.5  Lambda — funciones de una línea

```python
# Función normal:
def cuadrado(x):
    return x ** 2

# Lambda (equivalente):
cuadrado = lambda x: x ** 2

# Se usan donde esperan una función como argumento:
sorted(personas, key=lambda p: p["edad"])
map(lambda x: x * 2, [1, 2, 3])           # → [2, 4, 6]
filter(lambda x: x > 2, [1, 2, 3, 4])    # → [3, 4]
```

Lambda solo sirve para expresiones chicas. Si necesitás más de una línea, usá
`def`.

### 11.6  Scope — ¿dónde vive una variable?

```python
x = 10                      # variable GLOBAL — existe en todo el archivo

def funcion():
    y = 20                   # variable LOCAL — existe solo dentro de la función
    print(x)                 # puede LEER la global (x=10)
    print(y)                 # puede leer la local (y=20)
    
    x = 30                   # ❌ no modifica la global, CREA una local x
    print(x)                 # → 30 (pero solo adentro de la función)

funcion()
print(x)                     # → 10 (la global no se modificó)
```

**Para modificar una global:**

```python
x = 10

def funcion():
    global x                 # "Python, la x que sigue es la global"
    x = 20

funcion()
print(x)                     # → 20 (ahora sí se modificó)
```

**`nonlocal`** (para funciones dentro de funciones):

```python
def externa():
    x = 10
    def interna():
        nonlocal x           # "la x del scope de arriba"
        x = 20
    interna()
    print(x)                 # → 20
```

---

## 12. 🧱  Clases y POO (Programación Orientada a Objetos)

📖 **In English:** Classes combine data and behavior. __init__ is the constructor, self refers to the instance. Inheritance, method overriding, and @classmethod are key features.


### 12.1  Clase básica

Una **clase** es un molde para crear objetos. Un **objeto** es una instancia
de una clase.

```python
class Usuario:
    """Representa un usuario del sistema."""

    def __init__(self, nombre: str, email: str):
        """Constructor: se ejecuta cuando creás un nuevo Usuario."""
        self.nombre = nombre          # atributo de instancia
        self.email = email
        self.activo = True             # valor por defecto

    def saludar(self) -> str:
        """Método: una función que pertenece al objeto."""
        return f"Hola, soy {self.nombre}"


# Crear instancias (objetos):
usuario1 = Usuario("Leandro", "le@mail.com")
usuario2 = Usuario("Ana", "ana@mail.com")

# Usar:
print(usuario1.saludar())       # → "Hola, soy Leandro"
print(usuario1.nombre)          # → "Leandro"
print(usuario1.activo)          # → True
```

**Conceptos clave:**

| Concepto          | Explicación                                       |
|:------------------|:--------------------------------------------------|
| `class`           | Palabra clave para definir una clase              |
| `__init__`        | Constructor — se llama automáticamente al crear un objeto |
| `self`            | Es el **propio objeto**. Siempre es el primer parámetro |
| `self.nombre`     | Atributo del objeto — "guardar en el objeto"       |
| `método`          | Una función que pertenece a la clase, recibe `self`|

### 12.2  Herencia

```python
class UsuarioPremium(Usuario):          # hereda de Usuario
    """Un usuario con beneficios extra."""

    def __init__(self, nombre: str, email: str, nivel: int):
        super().__init__(nombre, email)  # llama al constructor del PADRE
        self.nivel = nivel

    def saludar(self) -> str:
        """SOBREESCRIBE el método del padre."""
        return f"🌟 Hola, soy {self.nombre} (nivel {self.nivel})"


premium = UsuarioPremium("Leandro", "le@mail.com", 3)
print(premium.saludar())        # → "🌟 Hola, soy Leandro (nivel 3)"
print(premium.email)            # → "le@mail.com" (heredado)
```

| Concepto        | Significado                                  |
|:----------------|:---------------------------------------------|
| `class A(B)`    | "A hereda de B" — A tiene todo lo de B       |
| `super().__init__()` | Llama al constructor del padre           |
| Sobrescribir    | Definir un método con el mismo nombre que el padre |

### 12.3  `@staticmethod` — método estático

No recibe `self` ni `cls`. Es solo una función que está adentro de la clase
por organización.

```python
class Calculadora:
    @staticmethod
    def sumar(a, b):
        return a + b         # no usa self ni cls

Calculadora.sumar(3, 4)      # → 7 (se llama sin crear instancia)
```

### 12.4  `@classmethod` — método de clase

Recibe `cls` (la clase misma, no la instancia). Se usa para constructores
alternativos.

```python
class Usuario:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email

    @classmethod
    def desde_csv(cls, linea: str):
        """Crea un Usuario a partir de una línea de CSV."""
        partes = linea.split(",")          # "Leandro,le@mail.com" → ["Leandro", "le@mail.com"]
        return cls(partes[0], partes[1])   # cls es la clase Usuario

user = Usuario.desde_csv("Leandro,le@mail.com")
```

### 12.5  `@property` — propiedades calculadas

Te permite definir un método que se usa como si fuera un atributo.

```python
class Rectangulo:
    def __init__(self, base: float, altura: float):
        self.base = base
        self.altura = altura

    @property
    def area(self) -> float:
        """Se usa como atributo, pero se calcula cada vez."""
        return self.base * self.altura

r = Rectangulo(5, 3)
print(r.area)               # → 15   (sin paréntesis, como si fuera atributo)
```

**Sin `@property`** tendrías que llamar `r.area()`. Con `@property` es `r.area`.

### 12.6  Dunder methods — los métodos mágicos

Los que empiezan y terminan con `__`. Python los llama automáticamente.

```python
class Persona:
    def __init__(self, nombre: str, edad: int):
        self.nombre = nombre
        self.edad = edad

    def __str__(self) -> str:
        """Qué se muestra cuando hacés print() o str()."""
        return f"{self.nombre} ({self.edad} años)"

    def __repr__(self) -> str:
        """Representación para debug (consola, REPL)."""
        return f"Persona('{self.nombre}', {self.edad})"

    def __len__(self) -> int:
        """Qué devuelve len()."""
        return self.edad

    def __eq__(self, otro) -> bool:
        """Qué significa == para esta clase."""
        if not isinstance(otro, Persona):
            return False
        return self.nombre == otro.nombre and self.edad == otro.edad


p = Persona("Leandro", 30)
print(p)             # → "Leandro (30 años)"      (llama __str__)
str(p)               # → "Leandro (30 años)"
repr(p)              # → "Persona('Leandro', 30)" (llama __repr__)
len(p)               # → 30                      (llama __len__)
p == Persona("Leandro", 30)   # → True            (llama __eq__)
```

| Método          | Cuándo se llama           | Uso                         |
|:----------------|:--------------------------|:----------------------------|
| `__init__`      | Al crear el objeto        | Constructor                 |
| `__str__`       | `print()`, `str()`        | Representación para humanos |
| `__repr__`      | Consola, debug            | Representación para devs    |
| `__len__`       | `len(objeto)`             | Longitud                    |
| `__eq__`        | `objeto == otro`          | Comparación de igualdad     |
| `__add__`       | `objeto + otro`           | Suma / concatenación        |

---

## 13. 📦  Módulos e imports

📖 **In English:** Modules are .py files. Use 'import re' or 'from re import match'. __name__ == '__main__' guards execution when imported.


### 13.1  ¿Qué es un módulo?

Un **módulo** es cualquier archivo `.py`. El nombre del módulo es el nombre del
archivo (sin `.py`).

```python
# archivo: saludos.py
def saludar(nombre):
    return f"Hola {nombre}"

DESPEDIDA = "Chau"
```

```python
# archivo: main.py (mismo directorio)

import saludos                                   # importa TODO el módulo
print(saludos.saludar("Leandro"))                 # → "Hola Leandro"
print(saludos.DESPEDIDA)                          # → "Chau"

from saludos import saludar                       # importa solo una función
print(saludar("Leandro"))                          # → "Hola Leandro"

from saludos import saludar as s                  # con alias
print(s("Leandro"))

from saludos import *                             # importa TODO (NO recomendado)
```

### 13.2  Paquetes — carpetas con módulos

Una carpeta que contiene `__init__.py` es un **paquete** (un conjunto de
módulos).

```
proyecto/
├── main.py
├── servicios/
│   ├── __init__.py        # (puede estar vacío)
│   └── procesador.py      # tiene función limpiar_datos()
└── modelos/
    ├── __init__.py
    └── usuario.py          # tiene clase Usuario
```

```python
# main.py
from servicios.procesador import limpiar_datos
from modelos.usuario import Usuario
```

### 13.3  `if __name__ == "__main__":` — el patrón del punto de entrada

Cuando Python ejecuta un archivo, define la variable `__name__` de esa forma:

- Si el archivo **se ejecuta directamente**: `__name__ = "__main__"`
- Si el archivo **se importa desde otro**: `__name__ = "nombre_del_modulo"`

```python
# archivo: scraper.py
def run():
    print("Ejecutando scraper...")

if __name__ == "__main__":
    # Esto SOLO se ejecuta si corrés python scraper.py
    # NO se ejecuta si hacés from scraper import run
    run()
```

**Sirve para:** que el archivo funcione como script Y como módulo importable.

---

## 14. ⚠️  Manejo de errores

📖 **In English:** Use try/except/else/finally. Catch specific exceptions (ValueError, TypeError). else runs if no exception, finally always runs. raise throws intentionally.


### 14.1  Jerarquía de excepciones

```
BaseException
 └── SystemExit          ← sys.exit()
 └── KeyboardInterrupt   ← Ctrl+C
 └── Exception           ← TODAS las excepciones normales
      └── AttributeError       ← objeto.funcion_que_no_existe
      └── TypeError            ← "2" + 3  (tipos incompatibles)
      └── ValueError           ← int("hola") (valor inválido)
      └── KeyError             ← dict[clave_que_no_existe]
      └── IndexError           ← lista[posición_inválida]
      └── FileNotFoundError    ← open("no_existe.txt")
      └── ZeroDivisionError    ← 10 / 0
      └── requests.RequestException  ← madre de errores de requests
```

**Regla de oro:** capturá la excepción **más específica posible**. No uses
`except:` (sin tipo) porque oculta errores que no esperabas.

### 14.2  Bloques completos

```python
try:
    archivo = open("datos.csv", "r")
    contenido = archivo.read()
except FileNotFoundError:
    logger.error("El archivo no existe")          # error específico
except PermissionError:
    logger.error("Sin permisos para leer")         # error específico
except Exception as e:
    logger.error(f"Error inesperado: {e}")         # captura todo lo demás
else:
    logger.info(f"Leídas {len(contenido)} líneas")  # solo si NO hubo error
finally:
    archivo.close()                                 # siempre, haya error o no
```

| Bloque     | Cuándo se ejecuta                        |
|:-----------|:-----------------------------------------|
| `try`      | El código que puede fallar               |
| `except`   | Si hay una excepción del tipo indicado   |
| `else`     | Si NO hubo excepción                     |
| `finally`  | **Siempre** — haya error o no            |

### 14.3  `with` — el context manager

Abrir archivos con `try/finally` para cerrarlos es tedioso. `with` lo hace
automático:

```python
# En vez de:
try:
    f = open("datos.csv", "r")
    contenido = f.read()
finally:
    f.close()

# Hacé esto:
with open("datos.csv", "r") as f:
    contenido = f.read()       # cuando termina el bloque, se cierra solo
```

**`with` se usa con cualquier "context manager":** archivos, conexiones de DB,
sesiones de requests, etc.

### 14.4  `raise` — lanzar tus propias excepciones

```python
def procesar(datos):
    if not datos:                                    # si la lista está vacía
        raise ValueError("No se encontraron datos para procesar")

    if len(datos) > 1000:
        raise ValueError(f"Demasiados datos: {len(datos)}")
```

Usá excepciones estándar (`ValueError`, `TypeError`, `KeyError`) a menos que
necesites una propia.

### 14.5  `assert` — afirmaciones (para debug, no para validación)

```python
def dividir(a, b):
    assert b != 0, "No se puede dividir por cero"   # si es False, lanza AssertionError
    return a / b
```

**`assert` NO se usa para validar datos reales** — se puede deshabilitar con
`python -O`. Usá `if` + `raise` para validación seria.

---

## 15. ⚡  List comprehensions y generadores

📖 **In English:** Concise syntax: [expr for item in iterable if condition]. Generator expressions ( ) save memory for large datasets. Dict and set comprehensions also exist.


### 15.1  List comprehension

Es una forma compacta de crear listas sin escribir un bucle for entero.

```python
# SIN comprehension (for tradicional):
pares = []
for i in range(10):
    if i % 2 == 0:
        pares.append(i)

# CON comprehension:
pares = [i for i in range(10) if i % 2 == 0]
```

**Anatomía:**

```
[     expresión     for    variable    in     iterable     if condición   ]
       │                │               │                    │
       └── qué          └── cada         └── de dónde         └── opcional
           guardás          elemento                            (solo si cumple)
```

**Más ejemplos:**

```python
[x * 2 for x in range(5)]                      # → [0, 2, 4, 6, 8]
[x for x in range(10) if x > 5]                # → [6, 7, 8, 9]
[nombre.upper() for nombre in ["ana", "juan"]] # → ["ANA", "JUAN"]

# Con dicts (el caso más común en scraping):
datos = [{"nombre": "Ana", "edad": 25}, {"nombre": "Leo", "edad": 30}]
nombres = [d["nombre"] for d in datos]          # → ["Ana", "Leo"]
mayores = [d for d in datos if d["edad"] > 18]  # → todos (filtro)
```

### 15.2  Dict comprehension

```python
{x: x * 2 for x in range(5)}           # → {0: 0, 1: 2, 2: 4, 3: 6, 4: 8}
{nombre: len(nombre) for nombre in ["Ana", "Juan"]}  # → {"Ana": 3, "Juan": 4}
```

### 15.3  Set comprehension

```python
{x % 3 for x in range(10)}              # → {0, 1, 2}  (elementos únicos)
```

### 15.4  Generator expression (paréntesis, no corchetes)

```python
# List comprehension → OCUPA MEMORIA YA
lista = [x * 2 for x in range(10_000_000)]   # 10 millones de enteros en RAM

# Generator expression → NO OCUPA, se evalúa al iterar
gen = (x * 2 for x in range(10_000_000))     # ocupa lo mismo que 1 entero

# Se usa igual:
for valor in gen:
    print(valor)

# O convertís a lista cuando realmente la necesitás:
lista = list(gen)
```

| Sintaxis        | Crea             | Evalúa     | Ocupa memoria |
|:----------------|:-----------------|:-----------|:--------------|
| `[x for x in r]`| `list`           | Ya mismo   | ✅  Mucha      |
| `(x for x in r)`| `generator`      | Al iterar  | ❌  Casi nada  |

**Pregunta típica de entrevista:**

```python
sum(x ** 2 for x in range(1000))   # suma cuadrados sin crear lista intermedia
#            ^^^^^^^^^^^^^^^^^^^^  esto es un generator expression (no lleva
#                                  paréntesis extra porque ya está en sum())
```

### 15.5  `yield` — generadores con estado

Un generador puede **pausar su ejecución** y continuar después:

```python
def contar_hasta(n):
    """Generador: cuenta de 0 a n, pausándose en cada número."""
    i = 0
    while i <= n:
        yield i                      # "pausa y devuelve i"
        i += 1

for num in contar_hasta(3):
    print(num)                       # → 0, 1, 2, 3

# Se puede convertir a lista:
list(contar_hasta(5))               # → [0, 1, 2, 3, 4, 5]
```

**Diferencias `return` vs `yield`:**

| `return`                        | `yield`                           |
|:--------------------------------|:----------------------------------|
| Termina la función              | Pausa la función, puede continuar |
| Devuelve un valor               | Devuelve un valor y espera        |
| La función se ejecuta una vez   | Se ejecuta de a pedazos           |

---

## 16. 🏷️  Type Hints — los tipos importan (pero no obligan)

📖 **In English:** Type hints document types: name: str = "Leandro". Use Optional, List, Dict from typing. Mypy checks types statically. Hints are not enforced at runtime.


### 16.1  ¿Qué son?

Los **type hints** son anotaciones que le decís a Python (y a otros
desarrolladores) qué tipo de dato espera una variable, parámetro o retorno.

**No afectan la ejecución** — Python los ignora en runtime. Sirven para:

1. Documentar el código
2. Que el editor te autocomplete
3. Que herramientas como `mypy` detecten errores antes de ejecutar

### 16.2  Hints básicos

```python
# Variables
nombre: str = "Leandro"
edad: int = 30
altura: float = 1.80
activo: bool = True

# Parámetros + retorno
def saludar(nombre: str) -> str:
    return f"Hola {nombre}"
```

### 16.3  Hints para colecciones

```python
from typing import List, Dict, Tuple, Set, Optional, Union, Any, Callable

# Lista de strings:
nombres: List[str] = ["Ana", "Juan"]

# Dict con clave string y valor entero:
edades: Dict[str, int] = {"Ana": 25, "Juan": 30}

# Tupla de string + int:
persona: Tuple[str, int] = ("Ana", 25)

# Set de enteros:
ids: Set[int] = {1, 2, 3}
```

### 16.4  `Optional` — puede ser None

```python
from typing import Optional

def buscar_usuario(id: int) -> Optional[str]:
    """Devuelve el nombre o None si no existe."""
    if id in base_datos:
        return base_datos[id]         # str
    return None                        # None
```

`Optional[str]` significa `str | None` (a partir de Python 3.10 podés escribir
`str | None` directamente).

### 16.5  `Union` — puede ser uno de varios tipos

```python
from typing import Union

def procesar(valor: Union[str, int]) -> str:
    """Acepta string O entero."""
    return str(valor)

# Python 3.10+:
def procesar(valor: str | int) -> str:
    return str(valor)
```

### 16.6  `Any` — cualquier tipo

```python
from typing import Any

def identidad(x: Any) -> Any:
    return x
```

### 16.7  `Callable` — una función

```python
from typing import Callable

def aplicar(funcion: Callable[[int, int], int], a: int, b: int) -> int:
    """Aplica una función que recibe dos ints y devuelve un int."""
    return funcion(a, b)

aplicar(lambda x, y: x + y, 3, 4)     # → 7
```

`Callable[[tipo_param1, tipo_param2], tipo_retorno]`

### 16.8  Type hints en funciones complejas

```python
from typing import List, Dict, Optional

def extraer_tabla(
    html: str,
    selector: str,
    encoding: Optional[str] = None
) -> List[Dict[str, str]]:
    """
    Extrae una tabla HTML.
    
    Args:
        html:     HTML crudo
        selector: Selector CSS de la tabla
        encoding: Codificación (opcional)
    
    Returns:
        Lista de diccionarios, cada uno = una fila
    """
    ...
```

**Lo que dice el type hint:**

- `html: str` → recibe un string
- `selector: str` → recibe un string
- `encoding: Optional[str] = None` → recibe un string o None, por defecto None
- `-> List[Dict[str, str]]` → devuelve una lista de diccionarios string→string

---

## 17. 🪤  Preguntas trampa clásicas

📖 **In English:** Common traps: mutable default arguments, is vs == with integers, late binding closures, modifying a list while iterating, shallow vs deep copy.


### 17.1  Mutable default argument

```python
def agregar(elemento, lista=[]):       # ← MAL
    lista.append(elemento)
    return lista

print(agregar(1))                      # → [1]
print(agregar(2))                      # → [1, 2]  ← ¡la lista default se reusa!
print(agregar(3))                      # → [1, 2, 3]
```

**¿Por qué pasa?** La lista `[]` se crea **una sola vez** cuando Python define
la función. No se crea una nueva cada vez que llamás a la función.

**Corrección:**

```python
def agregar(elemento, lista=None):     # ← BIEN
    if lista is None:
        lista = []
    lista.append(elemento)
    return lista
```

**Esto aplica a TODOS los mutables** como defaults: `[]`, `{}`, `set()`. Los
inmutables (`None`, `0`, `""`, `False`) no tienen este problema.

### 17.2  `is` vs `==`

Ya lo vimos en sección 9.1, pero acá va el ejemplo clásico:

```python
a = [1, 2, 3]
b = [1, 2, 3]

a == b          # → True   (mismo CONTENIDO)
a is b          # → False  (distinto OBJETO)

# Truco con enteros chicos:
x = 256
y = 256
x is y          # → True   (Python reusa enteros chicos por optimización)

x = 257
y = 257
x is y          # → False  (enteros grandes NO se reúsan)
```

**No confíes en `is` para comparar valores.** Usá `==` siempre, salvo para
`None` (`x is None`, `x is not None`).

### 17.3  Closure con late binding

```python
def crear_funciones():
    funciones = []
    for i in range(3):
        def f():
            return i
        funciones.append(f)
    return funciones

for f in crear_funciones():
    print(f())              # → 2, 2, 2  (no 0, 1, 2!)
```

**¿Por qué?** Las funciones guardan una **referencia** a `i`, no su valor.
Cuando se ejecutan, `i` ya vale 2 (el último valor del for).

**Solución:**

```python
def crear_funciones():
    funciones = []
    for i in range(3):
        def f(valor=i):     # captura el valor ACTUAL de i como default
            return valor
        funciones.append(f)
    return funciones
```

### 17.4  Modificar lista mientras la iterás

```python
nums = [1, 2, 3, 4, 5]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)       # ← MAL: estás modificando mientras iterás

print(nums)                  # → [1, 3, 5]   (funciona? en este caso sí, pero...

# Mejor:
nums = [n for n in nums if n % 2 != 0]   # crear NUEVA lista
```

### 17.5  Cadenas de comparación

```python
if a < b < c:           # ← funciona en Python (no en otros lenguajes)
    print("b está entre a y c")
```

### 17.6  Unpacking con `*` y `**`

```python
def suma(a, b, c):
    return a + b + c

nums = [1, 2, 3]
suma(*nums)                # → 6  (desempaqueta lista en argumentos)

datos = {"a": 1, "b": 2, "c": 3}
suma(**datos)              # → 6  (desempaqueta dict en kwargs)
```

---

## 18. ⚡  Cheatsheet de una página

```python
# ════════════════════════════════════════════════════════════════
# 🏷️  TIPOS
# ════════════════════════════════════════════════════════════════
entero = 42                # int — inmutable
decimal = 3.14             # float — inmutable
texto = "hola"             # str — inmutable
logico = True              # bool — inmutable
nada = None                # NoneType — inmutable
lista = [1, 2, 3]          # list — mutable, ordenada
tupla = (1, 2, 3)          # tuple — inmutable, ordenada
dic = {"a": 1}             # dict — mutable, clave→valor
conjunto = {1, 2, 3}       # set — mutable, única, sin orden

# ════════════════════════════════════════════════════════════════
# 📋  COLECCIONES
# ════════════════════════════════════════════════════════════════
len(x)                     # cantidad de elementos
x[0]                       # primer elemento
x[-1]                      # último elemento
x[1:3]                     # slicing (inicio:fin:paso)
x.append(4)                # agregar al final (lista)
x.sort()                   # ordenar in situ (lista)
sorted(x)                  # devolver nueva lista ordenada
x.get("clave", default)    # obtener del dict con default
"key" in x                 # existe? (strings, listas, dicts, sets)

# ════════════════════════════════════════════════════════════════
# 🔤  STRINGS
# ════════════════════════════════════════════════════════════════
f"Hola {nombre}"           # f-string (SIEMPRE USÁ ESTE)
texto.upper()              # mayúsculas
texto.lower()              # minúsculas
texto.strip()              # sacar espacios
texto.split(",")           # dividir en lista
", ".join(lista)           # unir lista en string
texto.replace("a", "b")    # reemplazar
len(texto)                 # longitud
texto[::-1]                # invertir

# ════════════════════════════════════════════════════════════════
# 🔄  CONTROL
# ════════════════════════════════════════════════════════════════
if x > 0: ...              # condición
for i in range(10): ...    # bucle numérico
for e in lista: ...        # bucle sobre colección
for i, e in enumerate(lista): ...   # índice + valor
while condicion: ...       # bucle condicional
break                      # salir del bucle
continue                   # siguiente iteración

# ════════════════════════════════════════════════════════════════
# 🏗️  FUNCIONES
# ════════════════════════════════════════════════════════════════
def fn(a: str, b: int = 0) -> bool:
    """Docstring."""
    return True

lambda x: x * 2            # función de una línea

# ════════════════════════════════════════════════════════════════
# ⚠️  ERRORES
# ════════════════════════════════════════════════════════════════
try:
    peligro()
except ValueError as e:
    pass
else:
    pass                   # solo si NO hubo error
finally:
    pass                   # siempre

with open("file.txt") as f: # context manager (se cierra solo)
    f.read()

raise ValueError("mensaje")

# ════════════════════════════════════════════════════════════════
# 🧱  CLASES
# ════════════════════════════════════════════════════════════════
class MiClase:
    def __init__(self, nombre: str):
        self.nombre = nombre
    def metodo(self) -> str:
        return self.nombre
    @staticmethod
    def estatico():
        pass
    @classmethod
    def de_clase(cls):
        return cls()
    @property
    def prop(self):
        return 42

class Hija(MiClase):
    def __init__(self, nombre: str, extra: int):
        super().__init__(nombre)
        self.extra = extra

# ════════════════════════════════════════════════════════════════
# ⚡  COMPREHENSION
# ════════════════════════════════════════════════════════════════
[x * 2 for x in range(10)]              # lista
[x for x in r if x % 2 == 0]            # con filtro
{x: x * 2 for x in range(5)}           # dict
{x % 3 for x in range(10)}             # set
(x for x in range(10_000_000))         # generator (no ocupa)

# ════════════════════════════════════════════════════════════════
# 🏷️  TYPE HINTS
# ════════════════════════════════════════════════════════════════
from typing import List, Dict, Optional, Union
List[str]                                # lista de strings
Dict[str, int]                           # dict string→int
Optional[str]                            # str | None
Union[str, int]                          # str o int

# ════════════════════════════════════════════════════════════════
# 🪤  TRAMPAS RECORDAR
# ════════════════════════════════════════════════════════════════
# 1. No uses mutables como defaults:  def fn(x, lista=None):
# 2. is ≠ == :  is = misma identidad, == = mismo valor
# 3. if lista:  (truthy) en vez de  if len(lista) > 0:
# 4. for-else se ejecuta solo si NO hubo break
```
