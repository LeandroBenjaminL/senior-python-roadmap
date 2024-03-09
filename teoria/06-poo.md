# 🧱  POO en Python — Programación Orientada a Objetos

> Todo lo que necesitás saber de POO para la entrevista.
> Desde "qué es un objeto" hasta herencia múltiple, properties, dunder methods,
> dataclasses y abstract base classes — explicado como si no supieras nada.
>
> Si mencionás POO en la entrevista (y lo vas a hacer), esto es lo que tenés
> que tener clarísimo.

---

## 📖  Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | ¿Qué es POO? | Paradigma, clases vs objetos, analogía del molde |
| 2 | Clases y objetos | `class`, instancias, `__init__`, `self` |
| 3 | Atributos | De instancia, de clase, convención de privados |
| 4 | Métodos | De instancia, `@staticmethod`, `@classmethod` |
| 5 | Herencia | Clase padre → clase hija, `super()`, sobreescritura |
| 6 | Herencia múltiple | Varios padres, MRO, problemas de diamante |
| 7 | `@property` | Getters y setters al estilo Python |
| 8 | Dunder methods | `__str__`, `__repr__`, `__len__`, `__eq__`, `__add__`, `__getitem__`, `__call__` |
| 9 | `super()` en detalle | Llamada cooperativa, MRO |
| 10 | `@dataclass` | La forma moderna de escribir clases |
| 11 | Abstract Base Classes | `ABC`, `@abstractmethod`, interfaces |
| 12 | Composición vs Herencia | Cuándo usar cada uno, mixins |
| 13 | Encapsulamiento | `_` privado, `__` name mangling |
| 14 | Polimorfismo y Duck Typing | Si camina como pato... |
| 15 | POO en la entrevista | Cómo aplica a scraping, Datlas, FastAPI |
| 16 | Preguntas trampa de POO | Lo que siempre aparece |
| 17 | Cheatsheet POO | Una página con lo esencial |

---

## 1. 🤔  ¿Qué es POO?

📖 **In English:** Object-Oriented Programming organizes code around objects that combine data and behavior. Four pillars: encapsulation, inheritance, polymorphism, and abstraction.


### 1.1  El problema que resuelve

Imaginate que tenés que representar **usuarios** en tu programa. Podrías hacer:

```python
# Sin POO — datos sueltos:
nombre1 = "Leandro"
email1 = "le@mail.com"
edad1 = 30

nombre2 = "Ana"
email2 = "ana@mail.com"
edad2 = 25
```

Esto escala para el **culo**. Si tenés 1000 usuarios, tenés 3000 variables
sueltas. Si querés agregar un campo (`direccion`), tenés que agregar 1000
variables más.

Podrías usar un **diccionario**:

```python
usuario1 = {"nombre": "Leandro", "email": "le@mail.com", "edad": 30}
usuario2 = {"nombre": "Ana", "email": "ana@mail.com", "edad": 25}
```

Mejor, pero todavía frágil:

- Si escribís mal una clave (`"nombrE"`), no hay error hasta que la usás
- No podés asegurar que todos los usuarios tengan los mismos campos
- No tenés métodos asociados (ej: `usuario.saludar()`)

**POO resuelve esto:** creás un **molde** (clase) que define cómo son los
usuarios, y después creás **instancias** (objetos) de ese molde.

### 1.2  Clase ≠ Objeto

| Concepto | Analogía | En código |
|:---------|:---------|:----------|
| **Clase** | El molde de una galleta | `class Galleta:` |
| **Objeto (instancia)** | Una galleta hecha con ese molde | `g = Galleta()` |

La clase **define** cómo son los objetos. Los objetos **son** las cosas
concretas.

```python
# La clase es el plano:
class Casa:
    def __init__(self, metros: float):
        self.metros = metros

# Los objetos son casas reales:
casa1 = Casa(120)    # una casa de 120m²
casa2 = Casa(80)     # otra casa de 80m²
casa3 = Casa(200)    # otra casa de 200m²
```

Una clase. Infinitos objetos.

### 1.3  Los 4 pilares de POO

Si te preguntan "¿qué es POO?" en la entrevista, respondé con estos 4:

| Pilar | Qué es | Ejemplo |
|:------|:-------|:--------|
| **Encapsulamiento** | Ocultar los detalles internos | Los datos del objeto se acceden mediante métodos, no directamente |
| **Herencia** | Una clase puede heredar de otra | `UsuarioPremium(Usuario)` — todo lo de Usuario, más lo propio |
| **Polimorfismo** | Distintas clases responden al mismo mensaje | `usuario.saludar()` funciona igual en Usuario y UsuarioPremium |
| **Abstracción** | Ocultar complejidad, mostrar solo lo necesario | Una clase `Scraper` esconde cómo pide el HTML |

---

## 2. 🏗️  Clases y objetos — lo básico

📖 **In English:** A class is a blueprint. An object is an instance of a class. Classes define attributes (data) and methods (behavior). __init__ is the constructor that initializes new objects.


### 2.1  Definir una clase

```python
class Usuario:
    """Representa un usuario del sistema."""
    pass
```

`class Usuario:` define una clase. Por ahora no hace nada (`pass`). Podés
crear objetos:

```python
u = Usuario()
print(type(u))       # → <class '__main__.Usuario'>
print(isinstance(u, Usuario))   # → True
```

### 2.2  `__init__` — el constructor

`__init__` es un método especial que se ejecuta **automáticamente** cuando
creás un objeto. Ahí inicializás los atributos.

```python
class Usuario:
    def __init__(self, nombre: str, email: str):
        """Constructor: se llama AL CREAR un Usuario."""
        self.nombre = nombre           # guardar en el objeto
        self.email = email              # guardar en el objeto
        self.activo = True             # valor por defecto
        self.fecha_registro = "2026-07-06"  # fijo


# Crear objetos:
u1 = Usuario("Leandro", "le@mail.com")
u2 = Usuario("Ana", "ana@mail.com")

print(u1.nombre)        # → "Leandro"
print(u2.nombre)        # → "Ana"
print(u1.activo)        # → True
```

**¿Qué pasa exactamente cuando hacés `Usuario("Leandro", "le@mail.com")`?**

```
1. Python CREA un objeto vacío de tipo Usuario
2. Python LLAMA automáticamente a __init__
3. __init__ recibe el objeto como "self", y "Leandro" como "nombre", "le@mail.com" como "email"
4. Adentro: self.nombre = "Leandro"  → guarda "Leandro" DENTRO del objeto
5. El objeto se devuelve (no necesitás return)
```

**`self` NO es una palabra clave de Python.** Es una **convención**. Podría
llamarse `this` o `yo`:

```python
class Raro:
    def __init__(yo, nombre):
        yo.nombre = nombre    # funciona, pero NO lo hagas
```

Usá `self` siempre. Es lo que todo el mundo espera.

### 2.3  Métodos — funciones que pertenecen al objeto

```python
class Usuario:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email

    def saludar(self) -> str:
        """Un método: recibe self y puede acceder a los atributos."""
        return f"Hola, soy {self.nombre}"

    def cambiar_email(self, nuevo: str):
        """Otro método: modifica un atributo."""
        self.email = nuevo
```

```python
u = Usuario("Leandro", "le@mail.com")
print(u.saludar())           # → "Hola, soy Leandro"
u.cambiar_email("nuevo@mail.com")
print(u.email)               # → "nuevo@mail.com"
```

**Llamar un método:**

```python
u.saludar()             # → Python lo convierte en Usuario.saludar(u)
#       ^^^^^^^^                    ^^^^^^^^^^^^^^^^^^^^
#       │                           └── es equivalente a esto:
#       └── sintaxis común           Usuario.saludar(u)
```

Siempre se pasa `self` automáticamente. Nunca escribas `u.saludar(self)`.

---

## 3. 🏷️  Atributos — los datos del objeto

📖 **In English:** Attributes store object state. Instance attributes are unique per object (self.name). Class attributes are shared across all instances (ClassName.count). Use @property for computed attributes.


### 3.1  Atributos de instancia

Son los que definís con `self.atributo = valor`. **Pertenecen al objeto** —
cada objeto tiene los suyos.

```python
u1 = Usuario("Leandro", "le@mail.com")
u2 = Usuario("Ana", "ana@mail.com")

print(u1.nombre)       # → "Leandro"
print(u2.nombre)       # → "Ana"  (cada uno tiene el suyo)
```

### 3.2  Atributos de clase

Son atributos que **comparten todas las instancias** de la clase. Se definen
afuera del `__init__`.

```python
class Usuario:
    especie = "Humano"                  # atributo de CLASE
    contador = 0                        # compartido por todos

    def __init__(self, nombre: str):
        self.nombre = nombre
        Usuario.contador += 1           # cuenta cuántos usuarios se crearon
```

```python
print(Usuario.especie)      # → "Humano"   (desde la clase)

u1 = Usuario("Leandro")
u2 = Usuario("Ana")

print(u1.especie)           # → "Humano"   (hereda de la clase)
print(u2.especie)           # → "Humano"
print(Usuario.contador)     # → 2          (contador compartido)

# Si modificás un atributo de clase desde la instancia:
u1.especie = "Alien"        # NO modifica el de clase, crea uno NUEVO en la instancia
print(u1.especie)           # → "Alien"    (atributo de instancia, tapa al de clase)
print(u2.especie)           # → "Humano"   (sigue siendo el de clase)
print(Usuario.especie)      # → "Humano"   (el de clase no se tocó)
```

### 3.3  Convención de "privados"

Python **no tiene** atributos privados `private` como Java. Todo es accesible.
Pero hay una **convención**:

| Convención | Significado | Ejemplo |
|:-----------|:------------|:--------|
| `self.nombre` | Público — usalo tranquilo | `self.nombre` |
| `self._nombre` | **Protegido** — por convención, no toques desde afuera | `self._internal_id` |
| `self.__nombre` | **Name mangling** — Python lo ofusca para evitar accidentes | `self.__password` |

```python
class Ejemplo:
    def __init__(self):
        self.publico = "accesible"
        self._protegido = "no tocar"     # convención
        self.__privado = "muy privado"   # name mangling

e = Ejemplo()
print(e.publico)           # → "accesible"       ✅
print(e._protegido)        # → "no tocar"        ⚠️  funciona, pero no deberías
print(e.__privado)         # → AttributeError!   ❌ no existe con ese nombre

# El name mangling lo renombra a:
print(e._Ejemplo__privado)  # → "muy privado"   (sigue siendo accesible, pero ofuscado)
```

**Regla práctica:** usá `_` para marcar "esto es interno, no lo toques desde
afuera". No usés `__` a menos que sepas por qué lo necesitás.

### 3.4  `__dict__` — el diccionario interno del objeto

Cada objeto tiene un diccionario con todos sus atributos:

```python
u = Usuario("Leandro", "le@mail.com")
print(u.__dict__)
# → {"nombre": "Leandro", "email": "le@mail.com", "activo": True}
```

Podés modificarlo directamente:

```python
u.__dict__["nombre"] = "NuevoNombre"
print(u.nombre)              # → "NuevoNombre" (modificado)
```

No lo hagas en producción, pero sabé que existe.

---

## 4. 🎯  Tipos de métodos

📖 **In English:** Instance methods (self) work on object state. Class methods (@classmethod, cls) work on class state. Static methods (@staticmethod) are utility functions grouped with the class.


### 4.1  Método de instancia (el normal)

Recibe `self` y puede acceder a todo del objeto.

```python
class Usuario:
    def __init__(self, nombre: str):
        self.nombre = nombre

    def saludar(self) -> str:          # método de instancia
        return f"Hola {self.nombre}"
```

### 4.2  `@staticmethod` — método estático

**No recibe** `self` ni `cls`. Es una función común que está adentro de la
clase por organización nomás.

```python
class Calculadora:
    @staticmethod
    def sumar(a: int, b: int) -> int:
        return a + b

    @staticmethod
    def multiplicar(a: int, b: int) -> int:
        return a * b
```

```python
Calculadora.sumar(3, 4)        # → 7   (se llama sin crear instancia)
Calculadora.multiplicar(2, 5)  # → 10
```

| Característica | Método normal | `@staticmethod` |
|:---------------|:--------------|:----------------|
| Recibe `self`  | ✅ Sí          | ❌ No            |
| Puede acceder a atributos del objeto | ✅ Sí | ❌ No |
| Necesita instancia para llamarse | ✅ Sí | ❌ No, se llama desde la clase |
| Para qué sirve | Operar con datos del objeto | Función de utilidad agrupada en la clase |

### 4.3  `@classmethod` — método de clase

Recibe `cls` (la clase misma, no la instancia). Se usa para **constructores
alternativos**.

```python
class Usuario:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email

    @classmethod
    def desde_csv(cls, linea: str):
        """Crea un Usuario desde una línea de CSV: 'Leandro,le@mail.com'"""
        partes = linea.split(",")               # → ["Leandro", "le@mail.com"]
        return cls(partes[0], partes[1])        # cls es Usuario (la clase)

    @classmethod
    def administrador(cls, nombre: str):
        """Crea un usuario admin."""
        return cls(nombre, f"{nombre}@admin.com")

# Uso:
u1 = Usuario.desde_csv("Leandro,le@mail.com")
u2 = Usuario.administrador("root")
```

**`cls`** es la clase en sí. Si heredás, `cls` apunta a la clase hija.

```python
class UsuarioPremium(Usuario):
    pass

up = UsuarioPremium.desde_csv("Ana,ana@mail.com")
# cls adentro de desde_csv() apunta a UsuarioPremium, no a Usuario
```

### 4.4  Tabla comparativa de métodos

| Tipo | Recibe | Se llama desde | Sirve para |
|:-----|:-------|:---------------|:-----------|
| **Instancia** | `self` | `objeto.metodo()` | Acceder a datos del objeto |
| **`@staticmethod`** | Nada | `Clase.metodo()` o `objeto.metodo()` | Funciones utils agrupadas |
| **`@classmethod`** | `cls` | `Clase.metodo()` | Constructores alternativos |

---

## 5. 👨‍👦  Herencia

📖 **In English:** Inheritance creates a parent-child relationship between classes. The child inherits all methods and attributes from the parent and can override or extend them. Use super() to call parent methods.


### 5.1  Herencia simple

Una clase puede **heredar** de otra: recibe todos sus atributos y métodos, y
puede agregar o modificar los propios.

```python
class Animal:
    def __init__(self, nombre: str):
        self.nombre = nombre

    def hacer_sonido(self) -> str:
        return "..."

class Perro(Animal):                    # Perro HEREDA de Animal
    def hacer_sonido(self) -> str:       # SOBREESCRIBE el método
        return "Guau!"

class Gato(Animal):                      # Gato hereda de Animal
    def hacer_sonido(self) -> str:       # SOBREESCRIBE
        return "Miau!"
```

```python
animal = Animal("genérico")
perro = Perro("Fido")
gato = Gato("Michi")

print(animal.hacer_sonido())     # → "..."
print(perro.hacer_sonido())      # → "Guau!"
print(gato.hacer_sonido())       # → "Miau!"

print(perro.nombre)              # → "Fido"   (heredado de Animal)
```

**Terminología:**

| Concepto | Sinónimos |
|:---------|:----------|
| Clase que hereda | Hija, subclase, derivada |
| Clase de la que se hereda | Padre, superclase, base |

### 5.2  `super()` — llamar al padre

Cuando sobreescribís un método, a veces querés **agregar** comportamiento al
del padre, no reemplazarlo completamente.

```python
class Usuario:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email
        self.activo = True

    def saludar(self) -> str:
        return f"Hola, soy {self.nombre}"

class UsuarioPremium(Usuario):
    def __init__(self, nombre: str, email: str, nivel: int):
        super().__init__(nombre, email)      # llama al __init__ de Usuario
        self.nivel = nivel                    # atributo extra

    def saludar(self) -> str:
        base = super().saludar()              # "Hola, soy {nombre}"
        return f"🌟 {base} (nivel {self.nivel})"
```

```python
up = UsuarioPremium("Leandro", "le@mail.com", 3)
print(up.saludar())          # → "🌟 Hola, soy Leandro (nivel 3)"
print(up.activo)             # → True   (inicializado por el __init__ del padre)
```

**Sin `super().__init__()`, el constructor del padre NO se ejecuta.** Entonces
los atributos que crea el padre (`self.activo`) no existirían.

### 5.3  Sobre escritura de métodos

Podés reemplazar **cualquier** método del padre, no solo `__init__`:

```python
class Base:
    def metodo(self):
        print("Base")

class Hija(Base):
    def metodo(self):                    # sobreescribe
        print("Hija")

class HijaConSuper(Base):
    def metodo(self):
        super().metodo()                 # llama al de Base + algo más
        print("HijaConSuper")

Base().metodo()          # → "Base"
Hija().metodo()          # → "Hija"   (no llama al padre)
HijaConSuper().metodo()  # → "Base" + "HijaConSuper"
```

### 5.4  `isinstance()` e `issubclass()`

```python
class Animal: pass
class Perro(Animal): pass
class Gato(Animal): pass

p = Perro()

isinstance(p, Perro)        # → True  (p es un Perro)
isinstance(p, Animal)       # → True  (p también es Animal, por herencia)
isinstance(p, Gato)         # → False

issubclass(Perro, Animal)   # → True  (Perro hereda de Animal)
issubclass(Gato, Animal)    # → True
issubclass(Perro, Gato)     # → False
```

**`isinstance`** chequea si un objeto ES una instancia de una clase (o de una
subclase de esa clase). Se usa mucho para type-checking:

```python
def procesar(usuario):
    if not isinstance(usuario, Usuario):
        raise TypeError("Esperaba un Usuario")
    # ...
```

---

## 6. 👨‍👩‍👧‍👦  Herencia múltiple

📖 **In English:** Inheritance creates a parent-child relationship between classes. The child inherits all methods and attributes from the parent and can override or extend them. Use super() to call parent methods.


### 6.1  Una clase puede heredar de varias

```python
class A:
    def metodo(self):
        return "A"

class B:
    def metodo(self):
        return "B"

class C(A, B):             # C hereda de A y de B
    pass

c = C()
print(c.metodo())           # → "A"   (gana A, el primero en la lista)
```

**¿Qué pasa si varios padres tienen el mismo método?** Python busca en orden:
primero la clase hija, después los padres en el orden en que se declararon.

### 6.2  MRO — Method Resolution Order

El **MRO** es el orden en que Python busca los métodos. Lo podés ver con
`Clase.__mro__` o `Clase.mro()`:

```python
print(C.__mro__)
# → (<class '__main__.C'>, <class '__main__.A'>, <class '__main__.B'>, <class 'object'>)
```

**Regla del MRO (C3 Linearization):**

1. Buscá en la clase actual
2. Si no está, seguí el orden de los padres (como se declararon)
3. Si hay un abuelo común, se procesa después de todos los padres
4. Si no está en ninguno, revisá `object` (la clase de la que todo hereda)

### 6.3  El problema del diamante

```python
class A:
    def metodo(self):
        print("A")

class B(A):
    def metodo(self):
        print("B")

class C(A):
    def metodo(self):
        print("C")

class D(B, C):            # D hereda de B y C, que heredan de A
    pass

d = D()
d.metodo()                # → "B"   (¡no hay ambigüedad!)
print(D.__mro__)
# → (D, B, C, A, object)
```

Python **resuelve** el problema del diamante con el MRO. No hay ambigüedad
porque el orden está definido: D → B → C → A.

### 6.4  `super()` con herencia múltiple

`super()` no solo llama al padre, **sigue el MRO**:

```python
class A:
    def __init__(self):
        print("A.__init__")

class B(A):
    def __init__(self):
        print("B.__init__")
        super().__init__()

class C(A):
    def __init__(self):
        print("C.__init__")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D.__init__")
        super().__init__()

d = D()
# → D.__init__
# → B.__init__
# → C.__init__
# → A.__init__
```

**Cada `super().__init__()` sigue el MRO y llama al siguiente en la cadena,**
no solo al padre directo. Por eso es importante que TODAS las clases en la
cadena llamen a `super().__init__()`, aunque no hereden de nadie "visible".

---

## 7. 🔒  `@property` — getters y setters

📖 **In English:** The @property decorator turns a method into a read-only attribute. Getter (@property), setter (@x.setter), and deleter (@x.deleter) provide controlled access to internal attributes.


### 7.1  El problema

A veces querés controlar cómo se accede o modifica un atributo. En otros
lenguajes harías getters y setters:

```java
// Java:
public void setEdad(int edad) {
    if (edad < 0) throw new Error("Edad inválida");
    this.edad = edad;
}
public int getEdad() {
    return this.edad;
}
```

En Python no se hace así. Usamos `@property`.

### 7.2  Property básica (getter)

```python
class Persona:
    def __init__(self, nombre: str, edad: int):
        self.nombre = nombre
        self._edad = edad              # _edad = "privado por convención"

    @property
    def edad(self) -> int:
        """Getter: se accede como atributo, pero es un método."""
        return self._edad
```

```python
p = Persona("Leandro", 30)
print(p.edad)               # → 30   (sin paréntesis, como atributo)
#       ^^^^^^^^
#       esto llama al método edad() decorado con @property
```

**Sin `@property`** tendrías que hacer `p.edad()`. Con `@property` es `p.edad`.

### 7.3  Setter (con `@atributo.setter`)

```python
class Persona:
    def __init__(self, nombre: str, edad: int):
        self.nombre = nombre
        self._edad = edad

    @property
    def edad(self) -> int:
        return self._edad

    @edad.setter
    def edad(self, valor: int):
        """Setter: se ejecuta cuando hacés p.edad = X"""
        if valor < 0:
            raise ValueError("La edad no puede ser negativa")
        if valor > 150:
            raise ValueError("Edad inválida")
        self._edad = valor
```

```python
p = Persona("Leandro", 30)
print(p.edad)               # → 30   (getter)
p.edad = 31                 # → pasa por el setter, valida, y asigna
print(p.edad)               # → 31
p.edad = -5                 # → ValueError! "La edad no puede ser negativa"
```

### 7.4  Deleter (con `@atributo.deleter`)

```python
@property
def edad(self):
    return self._edad

@edad.deleter
def edad(self):
    """Se ejecuta cuando hacés del p.edad"""
    print("Borrando edad...")
    del self._edad
```

```python
del p.edad                  # → "Borrando edad..."
```

No se usa tanto. Pero sabé que existe.

### 7.5  Propiedad calculada

Uno de los usos más comunes: un atributo que se **deriva** de otros datos.

```python
class Rectangulo:
    def __init__(self, base: float, altura: float):
        self.base = base
        self.altura = altura

    @property
    def area(self) -> float:
        """El área se calcula, no se guarda."""
        return self.base * self.altura

    @property
    def perimetro(self) -> float:
        return 2 * (self.base + self.altura)

r = Rectangulo(5, 3)
print(r.area)               # → 15   (se calcula cada vez)
r.base = 10
print(r.area)               # → 30   (se recalcula automáticamente)
```

**Ventaja:** no necesitás actualizar `area` cada vez que cambiás `base`. Se
calcula solo.

### 7.6  Property vs atributo directo

| Situación | Usá |
|:----------|:----|
| No necesitás control | Atributo directo (`self.edad`) |
| Necesitás validar al asignar | Property con setter |
| Necesitás calcular sobre la marcha | Property (getter) sin setter |
| Querés que sea de solo lectura | Property con getter, sin setter |

---

## 8. 🔮  Dunder Methods (métodos mágicos)

📖 **In English:** Dunder (double underscore) methods customize object behavior: __str__ (string representation), __repr__ (debug representation), __eq__ (equality), __lt__ (comparison), __len__ (length).


Los **dunder methods** (`__nombre__` = **d**ouble **under**score) son métodos
que Python llama **automáticamente** en ciertas situaciones.

### 8.1  `__str__` vs `__repr__`

Son los dos más importantes. **Distintas audiencias:**

| Método | Para quién | Cuándo se llama |
|:-------|:-----------|:----------------|
| `__str__` | Usuarios | `print(obj)`, `str(obj)` |
| `__repr__` | Desarrolladores | Consola, debug, logs |

```python
class Persona:
    def __init__(self, nombre: str, edad: int):
        self.nombre = nombre
        self.edad = edad

    def __str__(self) -> str:
        """Representación legible para humanos."""
        return f"{self.nombre} ({self.edad} años)"

    def __repr__(self) -> str:
        """Representación técnica (idealmente, que puedas copiar-pegar)."""
        return f"Persona('{self.nombre}', {self.edad})"

p = Persona("Leandro", 30)

print(p)            # → "Leandro (30 años)"        ← __str__
str(p)              # → "Leandro (30 años)"
repr(p)             # → "Persona('Leandro', 30)"    ← __repr__

# En consola (REPL):
# >>> p
# Persona('Leandro', 30)
```

**Regla de `__repr__`:** idealmente debería devolver algo que, si lo copiás y
pegás en Python, recrea el objeto.

### 8.2  `__len__` — longitud

```python
class Grupo:
    def __init__(self, miembros: list):
        self.miembros = miembros

    def __len__(self) -> int:
        return len(self.miembros)

g = Grupo(["Ana", "Juan", "Pedro"])
len(g)                  # → 3
```

### 8.3  `__eq__` — igualdad (`==`)

```python
class Persona:
    def __init__(self, nombre: str, edad: int):
        self.nombre = nombre
        self.edad = edad

    def __eq__(self, otro) -> bool:
        """¿Cuándo dos personas son iguales?"""
        if not isinstance(otro, Persona):
            return False
        return self.nombre == otro.nombre and self.edad == otro.edad

p1 = Persona("Leandro", 30)
p2 = Persona("Leandro", 30)
p3 = Persona("Ana", 25)

print(p1 == p2)             # → True   (sin __eq__, sería False)
print(p1 == p3)             # → False
```

**Sin `__eq__`**, Python compara por identidad (`is`). Dos objetos distintos
con los mismos valores nunca serían `==`.

### 8.4  `__add__` — suma / concatenación (`+`)

```python
class Punto:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

    def __add__(self, otro: "Punto") -> "Punto":
        """Suma dos puntos: (x1+x2, y1+y2)"""
        return Punto(self.x + otro.x, self.y + otro.y)

    def __repr__(self):
        return f"Punto({self.x}, {self.y})"

p1 = Punto(1, 2)
p2 = Punto(3, 4)
print(p1 + p2)               # → Punto(4, 6)
```

### 8.5  `__getitem__` — indexación (`objeto[clave]`)

```python
class Historial:
    def __init__(self):
        self._eventos = []

    def agregar(self, evento: str):
        self._eventos.append(evento)

    def __getitem__(self, index):
        """Permite usar objeto[0], objeto[1:3], etc."""
        return self._eventos[index]

    def __len__(self):
        return len(self._eventos)

h = Historial()
h.agregar("inicio")
h.agregar("procesando")
h.agregar("fin")

print(h[0])                 # → "inicio"       (usa __getitem__)
print(h[-1])                # → "fin"           (también funciona)
print(len(h))               # → 3               (usa __len__)

# También funciona for:
for evento in h:            # itera gracias a __getitem__
    print(evento)
```

### 8.6  `__call__` — objeto llamable (`objeto()`)

Hace que un objeto se comporte como una función:

```python
class Contador:
    def __init__(self):
        self.valor = 0

    def __call__(self):
        """Cada vez que llaman al objeto, incrementa."""
        self.valor += 1
        return self.valor

contador = Contador()
print(contador())           # → 1   (se llama __call__)
print(contador())           # → 2
print(contador())           # → 3
```

### 8.7  Tabla de dunder methods comunes

| Método | Cuándo se dispara | Sirve para |
|:-------|:------------------|:-----------|
| `__init__` | `Clase()` | Constructor |
| `__str__` | `print()`, `str()` | Representación para humanos |
| `__repr__` | Consola, debug | Representación técnica |
| `__len__` | `len(obj)` | Longitud |
| `__eq__` | `obj == otro` | Comparación de igualdad |
| `__ne__` | `obj != otro` | Comparación de desigualdad |
| `__lt__` | `obj < otro` | Menor que (para ordenar) |
| `__add__` | `obj + otro` | Suma / concatenación |
| `__sub__` | `obj - otro` | Resta |
| `__mul__` | `obj * otro` | Multiplicación |
| `__getitem__` | `obj[clave]` | Indexación |
| `__setitem__` | `obj[clave] = valor` | Asignación por índice |
| `__contains__` | `x in obj` | Pertenencia |
| `__call__` | `obj()` | Objeto llamable |
| `__enter__` / `__exit__` | `with obj:` | Context manager |
| `__hash__` | `hash(obj)` | Hashing (para usar como clave de dict) |

---

## 9. 🔗  `super()` en detalle

📖 **In English:** super() returns a proxy object that delegates method calls to parent classes. Used in __init__ to call parent constructors. Essential for cooperative multiple inheritance.


### 9.1  ¿Qué hace realmente `super()`?

Cuando llamás `super().metodo()`, Python **sigue el MRO** y encuentra el
siguiente método en la cadena.

```python
class A:
    def metodo(self):
        print("A")

class B(A):
    def metodo(self):
        print("B")
        super().metodo()          # → llama al siguiente en MRO

class C(B):
    def metodo(self):
        print("C")
        super().metodo()          # → llama al siguiente en MRO

C().metodo()
# → C
# → B
# → A
```

### 9.2  `super()` sin argumentos (Python 3+)

```python
class B(A):
    def metodo(self):
        super().metodo()          # Python 3 — no necesita argumentos

class B(A):
    def metodo(self):
        super(B, self).metodo()   # Python 2 — equivalente (no lo usés)
```

### 9.3  `super()` no es solo para el padre directo

Mucha gente cree que `super()` llama al "padre". Pero en herencia múltiple
sigue **todo el MRO**, no solo al padre directo.

```python
class A:
    def __init__(self):
        print("A.__init__")

class B(A):
    def __init__(self):
        print("B.__init__")
        super().__init__()

class C(A):
    def __init__(self):
        print("C.__init__")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D.__init__")
        super().__init__()

D()
# → D.__init__
# → B.__init__
# → C.__init__
# → A.__init__
```

**Por eso es importante que TODAS las clases llamen a `super().__init__()`,**
incluso las que están en el medio. Si `B` no llamara a `super().__init__()`,
la cadena se cortaría y `C` y `A` nunca inicializarían.

---

## 10. 📦  `@dataclass` — la forma moderna

📖 **In English:** @dataclass auto-generates __init__, __repr__, __eq__, and __hash__ from class attributes. Use frozen=True for immutability, order=True for comparison methods.


### 10.1  El problema

Escribir clases con datos es **tedioso**. Tenés que escribir `__init__`,
`__repr__`, `__eq__` cada vez:

```python
class Persona:
    def __init__(self, nombre: str, edad: int, email: str):
        self.nombre = nombre
        self.edad = edad
        self.email = email

    def __repr__(self):
        return f"Persona('{self.nombre}', {self.edad}, '{self.email}')"

    def __eq__(self, otro):
        if not isinstance(otro, Persona):
            return False
        return (self.nombre == otro.nombre and
                self.edad == otro.edad and
                self.email == otro.email)
```

Mucho código al pedo. Para eso existe `@dataclass`.

### 10.2  Con `@dataclass`

```python
from dataclasses import dataclass

@dataclass
class Persona:
    nombre: str            # ← type hint = campo OBLIGATORIO
    edad: int              # ← type hint = campo OBLIGATORIO
    email: str = ""        # ← con default = campo OPCIONAL
    activo: bool = True    # ← con default
```

```python
p1 = Persona("Leandro", 30, "le@mail.com")
p2 = Persona("Ana", 25)

print(p1)                     # → Persona(nombre='Leandro', edad=30, email='le@mail.com', activo=True)
print(p1 == p2)               # → False (compara todos los campos)
print(p1.nombre)              # → "Leandro"
```

**`@dataclass` genera automáticamente:**

| Método | Lo que hace |
|:-------|:------------|
| `__init__` | Inicializa todos los campos (en orden) |
| `__repr__` | Muestra todos los campos con sus valores |
| `__eq__` | Compara todos los campos |
| `__hash__` | Si se configura, genera hash |
| `__ne__` | Desigualdad |

### 10.3  Campos con valores por defecto

```python
from dataclasses import dataclass
from typing import List

@dataclass
class Usuario:
    nombre: str
    email: str
    edad: int = 30                # con default
    skills: List[str] = None      # ¡CUIDADO! No uses []
    activo: bool = True
```

```python
u1 = Usuario("Ana", "ana@mail.com")                 # edad=30 default
u2 = Usuario("Leo", "leo@mail.com", 25, ["Python"])  # explícito
```

**Los defaults deben ser inmutables** (misma regla que en funciones). Si
necesitás una lista vacía, usá `None` + `field`:

```python
from dataclasses import dataclass, field
from typing import List

@dataclass
class Usuario:
    nombre: str
    skills: List[str] = field(default_factory=list)   # ← cada instancia tiene su propia lista

u1 = Usuario("Ana")
u2 = Usuario("Leo")
u1.skills.append("Python")
print(u1.skills)       # → ["Python"]
print(u2.skills)       # → []   (cada uno tiene la suya)
```

### 10.4  `@dataclass(frozen=True)` — inmutable

```python
@dataclass(frozen=True)
class Punto:
    x: float
    y: float

p = Punto(1, 2)
p.x = 5                  # → FrozenInstanceError! (no se puede modificar)
```

### 10.5  `@dataclass` vs clase manual

| Aspecto | Clase manual | `@dataclass` |
|:--------|:-------------|:-------------|
| Líneas de código para clase simple | ~15 | ~3 |
| `__init__` automático | ❌ | ✅ |
| `__repr__` automático | ❌ | ✅ |
| `__eq__` automático | ❌ | ✅ |
| Control fino | Total | Limitado (pero suficiente) |
| Visibilidad en entrevistas | La vieja escuela | **Lo moderno, suma puntos** |

**Decilo así en la entrevista:**

> _"Para clases que son basicamente datos, uso `@dataclass`. Me ahorra escribir
> `__init__`, `__repr__` y `__eq__` a mano. Si necesito lógica, agrego métodos.
> Si necesito validación, uso properties."_

---

## 11. 📐  Abstract Base Classes (ABC)

📖 **In English:** ABCs define interfaces that subclasses must implement. Use ABC from abc module and @abstractmethod decorator. They enforce a contract — subclasses MUST implement abstract methods.


### 11.1  ¿Para qué sirven?

A veces querés definir una **interfaz**: "Toda clase que herede de mí **tiene
que** implementar estos métodos." La clase base no se puede instanciar.

```python
from abc import ABC, abstractmethod

class Animal(ABC):                    # ABC = Abstract Base Class
    """Clase abstracta — no se puede instanciar."""

    @abstractmethod
    def hacer_sonido(self) -> str:
        """Toda subclase DEBE implementar esto."""
        pass

    @abstractmethod
    def moverse(self) -> str:
        pass
```

Si intentás crear un `Animal()`, explota:

```python
a = Animal()            # TypeError! Can't instantiate abstract class
```

### 11.2  Implementación concreta

```python
class Perro(Animal):
    def hacer_sonido(self) -> str:
        return "Guau!"

    def moverse(self) -> str:
        return "Corre"

class Pato(Animal):
    def hacer_sonido(self) -> str:
        return "Cuac!"

    def moverse(self) -> str:
        return "Nada y camina"
```

```python
perro = Perro()
print(perro.hacer_sonido())      # → "Guau!"

# Si olvidás implementar alguno:
class Gato(Animal):
    def hacer_sonido(self) -> str:
        return "Miau!"
    # falta moverse()

gato = Gato()                     # TypeError! (falta moverse)
```

### 11.3  Para qué sirve en la práctica

```python
from abc import ABC, abstractmethod

class Scraper(ABC):
    """Interfaz para todos los scrapers del sistema."""

    @abstractmethod
    def fetch(self, url: str) -> str:
        """Obtener el HTML de una URL."""
        pass

    @abstractmethod
    def parse(self, html: str) -> list[dict]:
        """Parsear HTML a datos estructurados."""
        pass

    @abstractmethod
    def validate(self, datos: list[dict]) -> bool:
        """Validar que los datos tengan la estructura esperada."""
        pass


class BoletinScraper(Scraper):
    def fetch(self, url: str) -> str:
        # lógica concreta...
        return "<html>..."

    def parse(self, html: str) -> list[dict]:
        # lógica concreta...
        return [{"numero": "123"}]

    def validate(self, datos: list[dict]) -> bool:
        return len(datos) > 0


class ListaPepScraper(Scraper):
    def fetch(self, url: str) -> str:
        # lógica diferente...
        return '{"data": [...]}'

    def parse(self, html: str) -> list[dict]:
        # parsea JSON en vez de HTML
        return [{"nombre": "..."}]

    def validate(self, datos: list[dict]) -> bool:
        return all("nombre" in d for d in datos)
```

**Ventaja:** podés escribir funciones que reciban **cualquier** scraper:

```python
def ejecutar_scraper(scraper: Scraper, url: str):
    """Funciona con cualquier clase que herede de Scraper."""
    html = scraper.fetch(url)
    datos = scraper.parse(html)
    if scraper.validate(datos):
        print(f"OK: {len(datos)} registros")
    else:
        print("ERROR: validación falló")
```

Esto es **polimorfismo**: la función no sabe si recibe un `BoletinScraper` o un
`ListaPepScraper` — solo sabe que tiene `fetch()`, `parse()` y `validate()`.

### 11.4  `@abstractmethod` en no-ABC

Si usás `@abstractmethod` sin heredar de `ABC`, no pasa nada — el método
abstracto no se fuerza.

```python
class NoAbstracta:
    @abstractmethod           # está al pedo porque la clase no hereda de ABC
    def metodo(self):
        pass
```

---

## 12. 🔄  Composición vs Herencia

📖 **In English:** Inheritance creates a parent-child relationship between classes. The child inherits all methods and attributes from the parent and can override or extend them. Use super() to call parent methods.


### 12.1  ¿Cuál usar?

Esta es **la pregunta de diseño** más frecuente en entrevistas.

| Enfoque | Qué hace | Ejemplo |
|:--------|:---------|:--------|
| **Herencia** | "Es un" (is-a) | `Perro` **es un** `Animal` |
| **Composición** | "Tiene un" (has-a) | `Auto` **tiene un** `Motor` |

### 12.2  Herencia — "es un"

```python
class Animal:
    def respirar(self):
        print("respirando")

class Perro(Animal):
    def ladrar(self):
        print("Guau!")
```

`Perro` **es un** `Animal`. Tiene sentido porque `Perro` comparte todo lo de
`Animal` y agrega algo.

### 12.3  Composición — "tiene un"

```python
class Motor:
    def encender(self):
        print("Motor encendido")

class Auto:
    def __init__(self):
        self.motor = Motor()       # Auto TIENE UN Motor

    def arrancar(self):
        self.motor.encender()      # delega en el motor
```

`Auto` **tiene un** `Motor`. No hereda de `Motor`. Lo usa. Esto es
**composición**.

### 12.4  Cuándo usar cada uno

| Usá Herencia Cuando... | Usá Composición Cuando... |
|:-----------------------|:--------------------------|
| La subclase es un caso específico de la superclase | La clase usa otro objeto como parte de su funcionamiento |
| Querés reutilizar **comportamiento** | Querés reutilizar **funcionalidad** de forma flexible |
| La relación es clara ("Perro es un Animal") | La relación es de uso ("Auto tiene un Motor") |

**Preferí composición sobre herencia** (es un principio de diseño conocido).
La herencia crea acoplamiento fuerte: si cambiás el padre, todas las hijas se
ven afectadas. La composición es más flexible.

### 12.5  Mixins — el punto medio

Un **mixin** es una clase chica que agrega funcionalidad específica, sin ser
una "clase madre". Se usan con herencia múltiple.

```python
class LogeableMixin:
    """Mixin: agrega logging a cualquier clase."""
    def log(self, mensaje: str):
        print(f"[LOG] {self.__class__.__name__}: {mensaje}")

class SerializableMixin:
    """Mixin: agrega capacidad de serialización."""
    def to_dict(self) -> dict:
        return self.__dict__

class Usuario(LogeableMixin, SerializableMixin):
    def __init__(self, nombre: str):
        self.nombre = nombre
        self.log(f"Usuario {nombre} creado")     # del mixin

u = Usuario("Leandro")
print(u.to_dict())           # → {"nombre": "Leandro"} (del mixin)
```

**Convención:** los mixins tienen nombre terminado en `Mixin` o `-able`.

---

## 13. 🔐  Encapsulamiento en detalle

📖 **In English:** Encapsulation hides internal implementation details. Python uses naming conventions: _single (protected), __double (name-mangled). Expose controlled access through properties and methods.


### 13.1  No hay "privado" real en Python

A diferencia de Java o C++, Python **no tiene** atributos privados de verdad.
Todo es accesible. Lo que hay son **convenciones**.

```python
class Ejemplo:
    def __init__(self):
        self.publico = "todos pueden ver"
        self._protegido = "solo internamente"
        self.__privado = "name mangling"
```

```python
e = Ejemplo()
print(e.publico)          # ✅ → "todos pueden ver"
print(e._protegido)       # ⚠️ funciona, pero por convención no deberías
print(e.__privado)        # ❌ AttributeError
print(e._Ejemplo__privado) # ⚠️ "name mangling" — Python lo renombró
```

### 13.2  Name mangling (`__` doble guión bajo)

Cuando ponés `__` al principio de un atributo, Python le cambia el nombre
internamente:

```python
class A:
    def __init__(self):
        self.__secreto = 42

# Internamente, Python lo guarda como:
# self._A__secreto = 42
```

**¿Para qué sirve?** Para evitar colisiones en herencia:

```python
class A:
    def __init__(self):
        self.__valor = "A"          # → se guarda como _A__valor

class B(A):
    def __init__(self):
        super().__init__()
        self.__valor = "B"          # → se guarda como _B__valor (NO pisa al de A)

b = B()
print(b._A__valor)      # → "A"   (el de A sigue existiendo)
print(b._B__valor)      # → "B"   (el de B)
```

**Sin name mangling**, si ambos usaran `self.valor`, el de B pisaría al de A.
Con `__valor`, cada uno tiene el suyo.

**Regla práctica:** usá `_` para "interno". Usá `__` solo cuando sepas que
necesitás evitar colisiones en herencia. Que es casi nunca.

---

## 14. 🦆  Polimorfismo y Duck Typing

📖 **In English:** Duck typing: if it walks like a duck and quacks like a duck, it's a duck. Python doesn't check types at compile time — it checks behavior at runtime. Polymorphism allows different objects to respond to the same interface.


### 14.1  ¿Qué es polimorfismo?

**Polimorfismo** = "muchas formas". Significa que objetos de distintas clases
responden al **mismo mensaje** de forma diferente.

```python
class Perro:
    def sonido(self):
        return "Guau!"

class Gato:
    def sonido(self):
        return "Miau!"

class Vaca:
    def sonido(self):
        return "Muu!"

# Función polimórfica:
def hacer_sonido(animal):
    print(animal.sonido())

hacer_sonido(Perro())     # → "Guau!"
hacer_sonido(Gato())      # → "Miau!"
hacer_sonido(Vaca())      # → "Muu!"
```

`hacer_sonido()` no sabe (ni le importa) qué tipo de animal recibe. Solo
necesita que tenga un método `sonido()`.

### 14.2  Duck Typing

**"Si camina como pato y hace cuac como pato, entonces es un pato."**

Python no necesita que declares interfaces. Solo necesita que el objeto **tenga
los métodos** que esperás.

```python
class Pato:
    def nadar(self):
        print("Pato nadando")

class Barco:
    def nadar(self):                    # tiene el mismo método
        print("Barco navegando")

def hacer_nadar(cosa):
    cosa.nadar()                         # espera que tenga .nadar()

hacer_nadar(Pato())     # → "Pato nadando"
hacer_nadar(Barco())    # → "Barco navegando" (¡funciona!)
```

**Eso es duck typing:** no importa la clase, importa que tenga el método.
No necesitás herencia ni interfaces para esto.

### 14.3  Duck typing en la práctica — scraping

```python
def procesar_fuente(fuente):
    """
    Procesa cualquier fuente que tenga:
      - fetch()   → devuelve HTML o JSON
      - parse()   → devuelve list[dict]
      - validate() → devuelve bool
    """
    html = fuente.fetch()                  # no importa si es boletín o API
    datos = fuente.parse(html)             # cada uno parsea distinto
    if fuente.validate(datos):             # cada uno valida distinto
        return datos
    return []
```

No necesitás `ABC` para esto. Solo que los objetos tengan los métodos
esperados. Pero el ABC te da **seguridad**: si alguien crea una clase y se
olvida de implementar `parse()`, el error aparece al instanciar, no al ejecutar.

---

## 15. 💼  POO en la entrevista de Worldsys

📖 **In English:** For the interview: explain SOLID principles, composition over inheritance, when to use ABCs vs Protocols, and how Python's duck typing affects OOP design.


### 15.1  Cómo hablarlo

Si te preguntan por POO, **no te vayas por las ramas**. Conectalo con lo que
hacés:

**Scraping:**

> _"Cada fuente es una clase que hereda de una base Scraper. La base define el
> contrato: fetch, parse, validate. Cada fuente implementa su propia lógica.
> Usar `@abstractmethod` asegura que ninguna fuente se olvide de implementar
> un paso."_

**Datlas:**

> _"Uso `@dataclass` para los modelos de datos. Cuando subo un CSV, lo convierto
> a lista de objetos tipados en vez de diccionarios crudos. Gano autocompletado
> y evito errores de tipeo."_

**FastAPI:**

> _"FastAPI usa Pydantic, que son dataclasses con esteroides. Defino los schemas
> de request/response como clases, y FastAPI valida automáticamente."_

### 15.2  Ejemplo concreto para la entrevista

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import List, Optional
import hashlib


# ── Modelos ──────────────────────────────────────────────────────

@dataclass
class Entidad:
    """Una persona/empresa extraída de una fuente."""
    tipo_documento: str
    numero_documento: str
    nombre_completo: str
    fecha_scrapeo: str = "2026-07-06"
    hash_contenido: str = field(init=False)

    def __post_init__(self):
        """Se ejecuta DESPUÉS de __init__. Calcula el hash automático."""
        raw = f"{self.tipo_documento}{self.numero_documento}"
        self.hash_contenido = hashlib.sha256(raw.encode()).hexdigest()


# ── Interfaz ─────────────────────────────────────────────────────

class FuenteScraper(ABC):
    """Toda fuente debe implementar fetch → parse → validate."""

    @abstractmethod
    def fetch(self) -> str:
        """Obtener datos crudos (HTML, JSON)."""
        pass

    @abstractmethod
    def parse(self, raw: str) -> List[Entidad]:
        """Convertir datos crudos a objetos Entidad."""
        pass

    @abstractmethod
    def validate(self, entidades: List[Entidad]) -> bool:
        """Validar que los datos sean correctos."""
        pass


# ── Implementación concreta ─────────────────────────────────────

class BoletinScraper(FuenteScraper):
    def __init__(self, url: str):
        self.url = url

    def fetch(self) -> str:
        # Simula pedir HTML
        return "<html><table>...</table></html>"

    def parse(self, raw: str) -> List[Entidad]:
        # Simula extraer datos
        return [
            Entidad("DNI", "20123456", "Juan Pérez"),
            Entidad("DNI", "30123456", "Ana García"),
        ]

    def validate(self, entidades: List[Entidad]) -> bool:
        return all(
            e.tipo_documento and e.numero_documento
            for e in entidades
        )


# ── Uso ──────────────────────────────────────────────────────────

def ejecutar_y_guardar(scraper: FuenteScraper):
    """Función polimórfica: funciona con cualquier scraper."""
    raw = scraper.fetch()
    datos = scraper.parse(raw)
    if scraper.validate(datos):
        print(f"✅ {len(datos)} entidades extraídas")
        for e in datos:
            print(f"   {e.nombre_completo} — hash: {e.hash_contenido[:8]}...")
    else:
        print("❌ Validación falló")


ejecutar_y_guardar(BoletinScraper("https://boletin.ejemplo.com"))
```

**Lo que muestra este código:**

| Concepto | Dónde aparece |
|:---------|:--------------|
| `@dataclass` | Clase `Entidad` — modelo de datos |
| `field(init=False)` | `hash_contenido` — se calcula automático |
| `__post_init__` | Hook de dataclass que corre después de `__init__` |
| `ABC` + `@abstractmethod` | `FuenteScraper` — contrato para todas las fuentes |
| Herencia | `BoletinScraper(FuenteScraper)` |
| Polimorfismo | `ejecutar_y_guardar(scraper: FuenteScraper)` |
| Type hints | `List[Entidad]`, `-> bool` |

---

## 16. 🪤  Preguntas trampa de POO

📖 **In English:** Common traps: mutable default arguments, misunderstanding self, diamond problem in multiple inheritance, @staticmethod vs @classmethod, and monkey-patching dangers.


### 16.1  ¿Cuál es la diferencia entre `@staticmethod` y `@classmethod`?

| `@staticmethod` | `@classmethod` |
|:----------------|:---------------|
| No recibe nada especial | Recibe `cls` (la clase) |
| Es una función común agrupada en la clase | Puede crear instancias de la clase |
| No accede a la clase ni a instancias | Puede modificar atributos de clase |

### 16.2  ¿Se puede modificar un atributo de clase desde una instancia?

Sí, pero **no modifica** el de clase, crea uno nuevo en la instancia:

```python
class A:
    x = 10     # atributo de clase

a = A()
b = A()
a.x = 20       # crea un NUEVO atributo de instancia (no modifica el de clase)
print(a.x)     # → 20  (atributo de instancia, tapa al de clase)
print(b.x)     # → 10  (sigue siendo el de clase)
print(A.x)     # → 10  (el de clase no se tocó)
```

### 16.3  `self` — ¿es una palabra clave?

No. Es una **convención**. Podés llamarlo `this` o `yo`, pero nadie lo hace.
Siempre usá `self`.

### 16.4  ¿Python tiene sobrecarga de métodos?

**No.** No podés tener dos métodos con el mismo nombre y distintos parámetros.

```python
class A:
    def metodo(self, x):
        return x
    def metodo(self, x, y):    # ❌ esto PISA al anterior
        return x + y

a = A()
a.metodo(1)          # TypeError! (el primer método ya no existe)
```

Si necesitás comportamiento distinto según parámetros, usá valores por
defecto, `*args`, o type checking.

### 16.5  ¿Qué es el MRO? (Method Resolution Order)

El orden en que Python busca métodos cuando hay herencia. Se ve con
`Clase.__mro__`. Sigue el algoritmo C3 Linearization.

```python
class D(B, C):
    pass

print(D.__mro__)
# → D → B → C → A → object
```

### 16.6  ¿Cómo hacés que una clase sea inmutable?

Con `@dataclass(frozen=True)`:

```python
@dataclass(frozen=True)
class Punto:
    x: int
    y: int
```

O manualmente, pero es más tedioso.

### 16.7  ¿Cuándo usás ABC vs duck typing?

| Usá ABC... | Usá duck typing... |
|:-----------|:-------------------|
| Cuando querés una **interfaz explícita** | Cuando el "contrato" es informal |
| Varias clases van a implementar la misma interfaz | Solo necesitás que un par de objetos tengan el método |
| Querés que el error aparezca AL INSTANCIAR | Con que funcione en runtime, alcanza |

### 16.8  ¿Qué pasa si no llamás a `super().__init__()`?

El `__init__` del padre **no se ejecuta**. Los atributos que el padre
inicializa no van a existir.

```python
class Padre:
    def __init__(self):
        self.x = 10

class Hija(Padre):
    def __init__(self):
        pass                    # no llama a super().__init__()

h = Hija()
print(h.x)                      # AttributeError! nunca se creó
```

---

## 17. ⚡  Cheatsheet POO

```python
# ════════════════════════════════════════════════════════════════
# 🏗️  CLASE BÁSICA
# ════════════════════════════════════════════════════════════════
class Usuario:
    especie = "Humano"                  # atributo de CLASE (compartido)

    def __init__(self, nombre: str, email: str):  # constructor
        self.nombre = nombre            # atributo de INSTANCIA
        self.email = email
        self._interno = "protegido"     # convención "privado"

    def saludar(self) -> str:           # método de instancia
        return f"Hola {self.nombre}"

    @staticmethod
    def utilidad():                     # no recibe self ni cls
        return "método estático"

    @classmethod
    def desde_csv(cls, linea: str):     # recibe cls, crea instancias
        partes = linea.split(",")
        return cls(partes[0], partes[1])
```

```python
# ════════════════════════════════════════════════════════════════
# 👨‍👦  HERENCIA
# ════════════════════════════════════════════════════════════════
class UsuarioPremium(Usuario):
    def __init__(self, nombre: str, email: str, nivel: int):
        super().__init__(nombre, email)   # llama al padre
        self.nivel = nivel

    def saludar(self) -> str:             # sobreescribe
        return f"🌟 {super().saludar()} (nivel {self.nivel})"
```

```python
# ════════════════════════════════════════════════════════════════
# 🔒  PROPERTY
# ════════════════════════════════════════════════════════════════
class Persona:
    def __init__(self, nombre: str, edad: int):
        self._edad = edad

    @property
    def edad(self) -> int:
        return self._edad

    @edad.setter
    def edad(self, valor: int):
        if valor < 0:
            raise ValueError("Edad inválida")
        self._edad = valor
```

```python
# ════════════════════════════════════════════════════════════════
# 🔮  DUNDER METHODS
# ════════════════════════════════════════════════════════════════
class Punto:
    def __init__(self, x, y):            self.x, self.y = x, y
    def __str__(self):                   return f"P({self.x},{self.y})"
    def __repr__(self):                  return f"Punto({self.x}, {self.y})"
    def __eq__(self, o):                 return self.x == o.x and self.y == o.y
    def __add__(self, o):                return Punto(self.x+o.x, self.y+o.y)
    def __len__(self):                   return 2
```

```python
# ════════════════════════════════════════════════════════════════
# 📦  DATACLASS
# ════════════════════════════════════════════════════════════════
from dataclasses import dataclass, field

@dataclass
class Entidad:
    tipo_doc: str
    nro_doc: str
    nombre: str
    activo: bool = True
    tags: list = field(default_factory=list)
```

```python
# ════════════════════════════════════════════════════════════════
# 📐  ABC (INTERFAZ)
# ════════════════════════════════════════════════════════════════
from abc import ABC, abstractmethod

class Scraper(ABC):
    @abstractmethod
    def fetch(self) -> str:      pass
    @abstractmethod
    def parse(self, raw: str) -> list:  pass

class Boletin(Scraper):
    def fetch(self) -> str:              return "<html>..."
    def parse(self, raw: str) -> list:   return [{"dato": 1}]
```

```python
# ════════════════════════════════════════════════════════════════
# 🦆  DUCK TYPING
# ════════════════════════════════════════════════════════════════
def hacer_sonido(animal):
    print(animal.sonido())    # no importa la clase, importa el método

hacer_sonido(Perro())   # → "Guau!"
hacer_sonido(Gato())    # → "Miau!"
```

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| inheritance | herencia | class inheritance |
| polymorphism | polimorfismo | polymorphic behavior |
| encapsulation | encapsulamiento | data hiding and encapsulation |
| composition | composición | composition over inheritance |
| abstraction | abstracción | abstract base class |
| protocol | protocolo | Python Protocol (structural typing) |
| decorator | decorador | @decorator pattern |
| interface | interfaz | interface / abstract method |
