# 🕷️  Scraping — Teoría Completa (para humanos)

> Fundamentos teóricos y prácticos de web scraping.
> Todo explicado como si no supieras nada — porque en la entrevista te van a preguntar
> cosas que parecen obvias y justo ahí no te puede temblar la voz.
>
> Cada concepto en orden: primero entendés QUÉ es, después ves CÓMO se escribe.

---

## 📖  Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Cómo funciona la web | HTTP, URLs, servidores, headers |
| 2 | HTML y el DOM | Tags, atributos, árbol de nodos |
| 3 | requests | La biblioteca que pide páginas |
| 4 | BeautifulSoup | La que parsea HTML y extrae datos |
| 5 | Clase scraper completa | Todo junto como se usa en la realidad |
| 6 | Anti-detección | Cómo no ser bloqueado |
| 7 | Logging | El sistema de registro profesional |
| 8 | Guardar HTML crudo | El flight recorder |
| 9 | Paginación | Scrapear muchas páginas |
| 10 | Manejo de cambios | Qué pasa cuando el sitio se rediseña |
| 11 | Resumen final | El orden de las cosas |

---

## 1. 🌐  How the Web Works — Cómo funciona la web (HTTP)

📖 **In English:** When you type a URL into your browser, your computer sends
an HTTP request to a server. The server responds with HTML, which the browser
renders as a web page. As a scraper, you do the same thing programmatically:
send a request, receive the HTML, and extract the data you need.

### 1.1  What happens when you type a URL? / ¿Qué pasa cuando escribís una URL?

Antes de hablar de código, entendamos qué pasa **físicamente** cuando le pedís una
página a un servidor.

Imaginate que abrís el navegador y escribís:

```
https://ejemplo.com/boletin
```

Esto es una **URL** (Uniform Resource Locator). Una URL se divide en partes:

```
https://ejemplo.com/boletin
│      │                │
│      │                └──  PATH (camino / recurso)
│      └──  DOMAIN (dominio: el nombre del servidor)
└──  PROTOCOL (protocolo: cómo se comunican)
```

| Parte        | Qué es                                                | Ejemplo                            |
|:-------------|:------------------------------------------------------|:-----------------------------------|
| `https`      | Protocolo — las reglas del diálogo                    | `https` = HTTP con cifrado (seguro) |
| `ejemplo.com`| Dominio — nombre del servidor (lo traduce DNS)        | `google.com`, `worldsys.com`       |
| `/boletin`   | Path — qué recurso específico pedís                   | `/productos`, `/api/datos`         |
| `?page=2`    | Query string — parámetros extra (opcional)            | `?tipo=pep&page=1`                 |

> **DNS:** Cuando escribís `ejemplo.com`, tu computadora le pregunta a un sistema
> (DNS) "che, ¿a qué IP pertenece `ejemplo.com`?" y le responde algo como
> `93.184.216.34`. Después se conecta a esa IP. No lo necesitás programar — pasa
> solo, pero sabé que existe.

### 1.2  El viaje de ida y vuelta

```
TU CÓDIGO (el cliente)                   SERVIDOR (ejemplo.com)
      │                                           │
      │  ── GET /boletin ──────────────────────►  │
      │  Con headers:                              │
      │    User-Agent: Mozilla/5.0                 │
      │    Accept-Language: es-AR                  │
      │                                           │
      │  ◄─────── 200 OK ──────────────────────  │
      │  <html><body><h1>Boletín</h1>...          │
```

Esto es una **transacción HTTP**. Son 4 cosas que pasan siempre:

1. **VOS** (tu código) abrís una conexión al servidor
2. **VOS** mandás un pedido (request): _"dame `/boletin`"_
3. **EL SERVIDOR** procesa y te responde (response): _"tomá, acá está el HTML"_
4. **VOS** cerrás la conexión (o la reusás)

Tu laburo como scraper consiste en dos pasos:

| Paso                | Qué hace                                    | Biblioteca que usás |
|:--------------------|:--------------------------------------------|:--------------------|
| **1. PEDIR**        | Mandar un GET al servidor y recibir HTML    | `requests`          |
| **2. EXTRAER**      | Parsear el HTML y sacar los datos           | `BeautifulSoup`     |

No hay magia. No hay "inteligencia". Es pedir y extraer. Eso es scraping.

### 1.3  Métodos HTTP — los verbos del diálogo

HTTP define **métodos** (verbos) que indican qué querés hacer:

| Método        | Significado                   | ¿Se usa en scraping?                   |
|:--------------|:------------------------------|:---------------------------------------|
| **GET**       | Obtener / leer                | ✅ **Siempre** — pedir páginas          |
| **POST**      | Enviar datos (crear / enviar) | ⚠️  A veces — login, formularios        |
| **PUT**       | Reemplazar / actualizar       | ❌  Casi nunca                           |
| **PATCH**     | Actualizar parcialmente       | ❌  Casi nunca                           |
| **DELETE**    | Borrar                        | ❌  Casi nunca                           |

El 90% de tu scraping va a ser `GET`: _"dame esta página"_.

Usás `POST` solo cuando necesitás **enviar** datos — por ejemplo, llenar un
formulario de búsqueda o loguearte en un sitio.

### 1.4  Status codes — cómo te responde el servidor

Cuando el servidor responde, siempre manda un **código de 3 dígitos** que dice
cómo le fue:

| Código | Significado                    | En scraping                                    |
|:-------|:-------------------------------|:-----------------------------------------------|
| **200**| ✅  OK — todo bien              | Perfecto, procesá el HTML                       |
| **301 / 302**| 🔀  Redirección           | `requests` la sigue sola, no te preocupes       |
| **400**| ❌  Bad Request — mandaste algo mal | Revisá la URL o los parámetros que mandaste |
| **401**| 🔒  No autorizado               | Necesitás autenticación (token, cookie)         |
| **403**| 🚫  Prohibido                   | Te bloquearon o no tenés permiso                |
| **404**| 🔍  No encontrado               | La URL no existe — revisá si cambió             |
| **429**| ⏳  Too Many Requests           | **Te están rate limitando** — esperá y reintentá |
| **500**| 💥  Error interno               | El servidor se rompió — no es tu culpa           |
| **503**| 🚧  Service Unavailable        | El sitio está caído — reintentá más tarde        |

**Los únicos que importan en tu scraper:**

- **200** → seguís
- **429** → tenés que esperar (backoff)
- **403/404** → algo cambió en el sitio, revisá
- **500/503** → no es tu culpa, reintentá

### 1.5  Headers — la carta de presentación

Cuando le mandás un pedido a un servidor, además de decir _"dame esta página"`,
**mandás headers** (cabeceras). Son metadatos sobre el pedido.

Los servidores revisan estos headers para decidir si sos un humano o un bot:

```python
HEADERS = {
    "User-Agent":      "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
    "Accept":          "text/html,application/xhtml+xml",
    "Accept-Language": "es-AR,es;q=0.9,en;q=0.8",
    "Referer":         "https://google.com",
}
```

| Header            | Qué dice                         | Por qué importa en scraping                         |
|:------------------|:---------------------------------|:----------------------------------------------------|
| `User-Agent`      | "Yo soy este navegador"          | Un bot manda `python-requests/2.x` y se delata solo |
| `Accept`          | "Entiendo estos formatos"        | Un navegador pide HTML, un bot suele no mandarlo    |
| `Accept-Language` | "Hablo estos idiomas"            | Los bots no mandan idioma                           |
| `Referer`         | "Vengo de esta página"           | Simula que llegaste desde Google, no de la nada     |

> **Concepto clave:** Un bot sin headers es como alguien que entra a un negocio
> sin saludar. No está necesariamente mal PERO llama la atención. Si además
> entra 50 veces por segundo, salta. Si entra con un User-Agent de Firefox,
> saluda con `Accept-Language`, y entra cada 2-5 segundos... pasa piola.

---

## 2. 📄  HTML y el DOM — el lenguaje de las páginas

📖 **In English:** HTML is the language of web pages. The DOM (Document Object Model) is the tree structure that represents it. Understanding how HTML is structured is the foundation of web scraping.


### 2.1  ¿Qué es HTML?

HTML (**H**yper**T**ext **M**arkup **L**anguage) **no es un lenguaje de programación.**
No tiene lógica, no tiene variables, no tiene condiciones. Es un **lenguaje de
marcado** — describe la estructura de una página usando **tags** (etiquetas).

Pensalo como un documento de Word con estilos, pero en texto plano.

```html
<html>
  <body>
    <h1>Título principal</h1>
    <p>Un párrafo de texto.</p>
    <table>
      <tr>
        <td>Fila 1</td>
        <td>Dato 1</td>
      </tr>
      <tr>
        <td>Fila 2</td>
        <td>Dato 2</td>
      </tr>
    </table>
  </body>
</html>
```

Cada cosa entre `<...>` es un **tag**. Los tags vienen en pares:

- `<tag>` = apertura
- `</tag>` = cierre
- Lo que está entremedio = el **contenido**

Excepción: algunos tags se cierran solos como `<br>` o `<img>`.

### 2.2  Tags importantes en scraping

No necesitás sabértelos todos. Con estos te alcanza:

| Tag              | Qué es                        | ¿Aparece en scraping?                  |
|:-----------------|:------------------------------|:---------------------------------------|
| `<div>`          | Contenedor genérico (caja)    | ✅  Siempre — agrupa secciones          |
| `<table>`        | Tabla                         | ✅  **Muchos datos están acá**          |
| `<tr>`           | Fila de tabla ("table row")   | ✅                                       |
| `<td>`           | Celda de tabla ("table data") | ✅                                       |
| `<th>`           | Encabezado de columna         | ✅                                       |
| `<a>`            | Link / enlace ("anchor")      | ✅  Para seguir paginación              |
| `<span>`         | Texto en línea                | ⚠️  A veces tiene datos                 |
| `<ul>` / `<ol>`  | Lista desordenada / ordenada  | ✅                                       |
| `<li>`           | Item de lista                 | ✅                                       |
| `<form>`         | Formulario                    | ⚠️  Para login o búsqueda               |
| `<input>`        | Campo de formulario           | ⚠️                                       |

### 2.3  Atributos — la información extra de los tags

Además del tag en sí, los elementos pueden tener **atributos** que dan info extra:

```html
<table id="resultados" class="tabla-datos" data-fecha="2026-07-01">
  <tr class="fila activa" data-id="42">
    <td>Leandro</td>
  </tr>
</table>
```

| Atributo         | Cómo se usa en scraping como selector | Ejemplo de selector      |
|:-----------------|:--------------------------------------|:-------------------------|
| `id`             | `#` + nombre del id                   | `#resultados`            |
| `class`          | `.` + nombre de la clase              | `.tabla-datos`           |
| `data-*`         | `[data-*]`                            | `[data-fecha]`           |
| `href`           | `[href*="..."]`                       | `a[href*="pdf"]`         |

> **Regla de oro para elegir selectores estables:**
>
```
  id  ───────  MÁS estable  ──────  No se repite, casi no cambia
  │                                │
data-*  ────  Bastante estable  ──  Atributos personalizados, los define el dev
  │                                │
 class ────  Media estabilidad ───  Pueden cambiar con un rediseño
  │                                │
posición ──  MENOS estable  ──────  Si agregan un div arriba, todo se desplaza
```

### 2.4  El DOM (Document Object Model) — esto es FUNDAMENTAL

Cuando el navegador (o BeautifulSoup) lee el HTML, no lo trata como texto.
Lo convierte en un **árbol de nodos**. Eso se llama DOM.

Pensá en un árbol genealógico:

```
                    html
                     │
                    body
                  ┌──┴──────────────┐
                  │                 │
                 h1               table#datos
                  │              ┌────┴────┐
              "Título"          tr        tr
                              ┌─┴─┐     ┌─┴─┐
                             td  td     td  td
```

**Cada elemento es un nodo del árbol.** Podés preguntarle:

- _"¿Qué texto tenés?"_ → `elemento.get_text()`
- _"¿Quién es tu papá?"_ → `elemento.find_parent("tr")`
- _"¿Quién es tu hermano?"_ → `elemento.find_next_sibling("td")`

> **Esto es lo que hace BeautifulSoup:** toma el HTML crudo (un string gigante)
> y lo convierte en este árbol. Después, en vez de buscar con regex como un
> cavernícola, navegás el árbol con selectores CSS.

---

## 3. 📦  requests — la biblioteca para pedir páginas

📖 **In English:** The requests library is Python's most popular HTTP client. You use it to send GET requests and receive HTML responses. Always use a Session object for connection reuse and cookie persistence.


### 3.1  ¿Qué es `import requests`?

Cuando ves `import requests` al principio del código, estás haciendo esto:

"Python, dame acceso a la biblioteca `requests` para que pueda pedir páginas web."

Las **bibliotecas** (libraries) son código que otras personas escribieron para
que vos no tengas que reinventar la rueda. `requests` es la biblioteca más
usada de Python para hacer pedidos HTTP.

Si no existiera `requests`, tendrías que usar algo mucho más complicado
(`urllib` que viene con Python) que no es tan amigable.

Entonces:

```python
import requests        # importar toda la biblioteca
# ahora puedo usar cualquier cosa que esté dentro de requests

resp = requests.get("https://ejemplo.com", timeout=10)
#       ^^^^^^^^  ^^^
#       │         └── método GET (la función que hace el pedido)
#       └── la biblioteca que importé
```

Dato del orto: a `requests.get()` le decís **qué URL** y te devuelve un objeto
que contiene todo: el HTML, los headers, el status code, etc. Eso que devuelve
se llama **respuesta** y la guardás en una variable (en este caso `resp`).

### 3.2  GET básico

```python
import requests

resp = requests.get("https://ejemplo.com", timeout=10)
```

¿Qué pasó acá?

1. Llamaste a la **función** `requests.get()` (que vive dentro del módulo `requests`)
2. Le pasaste 2 **argumentos**: la URL (string) y `timeout=10` (cuántos segundos esperar máximo)
3. La función hizo el pedido al servidor, esperó la respuesta, y **devolvió** un objeto `Response`
4. Ese objeto lo guardaste en la variable `resp`

A partir de ahí podés preguntarle cosas a `resp`:

```python
resp.status_code    # → 200 (un número entero)
resp.text           # → "<html>..." (un string gigante con el HTML)
resp.url            # → "https://ejemplo.com" (la URL final, después de redirecciones)
resp.headers        # → {"Content-Type": "text/html", ...} (un diccionario)
resp.elapsed        # → timedelta(seconds=2, microseconds=312000) (cuánto tardó)
```

Cada una de esas es una **propiedad** del objeto `resp`. La sintaxis
`resp.algo` significa "del objeto `resp`, obtené la propiedad `algo`".

### 3.3  GET con headers (para parecer humano)

```python
headers = {
    "User-Agent":      "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
    "Accept-Language": "es-AR,es;q=0.9",
}

resp = requests.get("https://ejemplo.com", headers=headers, timeout=10)
#                                          ^^^^^^^  ^^^^^^^
#                                          │        └── este es el 3er argumento
#                                          └── "headers" es el 2do argumento
```

Acá `headers` es un **diccionario** de Python (`{}`). Un diccionario guarda
pares **clave → valor**:

| Clave              | Valor                                               |
|:-------------------|:----------------------------------------------------|
| `"User-Agent"`     | `"Mozilla/5.0 (X11; ...)"`                           |
| `"Accept-Language"`| `"es-AR,es;q=0.9"`                                  |

Cuando pasás `headers=headers`, estás diciendo:
_"Usá este diccionario como los headers del pedido."_

### 3.4  POST (para formularios o login)

A veces una página no te da los datos con GET porque tenés que enviar algo
primero (un formulario, un login, una búsqueda).

```python
payload = {"usuario": "admin", "password": "secreta"}
resp = requests.post("https://ejemplo.com/login", data=payload, timeout=10)
#                                                  ^^^^
#                                                  │
#                                                  └── "data" manda como formulario HTML
```

Si el servidor espera JSON en vez de formulario:

```python
resp = requests.post("https://ejemplo.com/api/login", json=payload, timeout=10)
#                                                      ^^^^
#                                                      │
#                                                      └── manda como JSON
#                                                          (pone Content-Type: application/json automático)
```

**Diferencia clave:** `data` manda como si llenaras un formulario HTML
(`Content-Type: application/x-www-form-urlencoded`), mientras que `json` manda
como JSON (`Content-Type: application/json`).

### 3.5  Session — la forma profesional

Si hacés varias requests al MISMO sitio, cada `requests.get()` suelto abre una
conexión nueva. Es más lento y menos eficiente. Además, si te logueás, la
siguiente request no recuerda tu login.

**Solución: `Session`** — una sesión que mantiene conexión y cookies abiertas.

```python
session = requests.Session()                      # creás la sesión
session.headers.update({                          # le configurás headers
    "User-Agent":      "Mozilla/5.0...",           #   que se van a usar
    "Accept-Language": "es-AR,es;q=0.9",           #   en TODAS las requests
})

# Ahora todas usan la misma sesión:
resp1 = session.get("https://ejemplo.com/pagina1", timeout=10)
resp2 = session.get("https://ejemplo.com/pagina2", timeout=10)
#      ^^^^^^^
#      │
#      └── notá que no es requests.get(), es session.get()
```

**Ventajas de Session resumidas:**

| Ventaja                    | Por qué importa                                      |
|:---------------------------|:-----------------------------------------------------|
| Reusa la conexión TCP      | Más rápido — no abre un enchufe nuevo cada vez        |
| Mantiene cookies           | Si te logueás, las siguientes requests siguen logueadas |
| Headers configurados una vez| No repetís `headers=...` en cada llamada              |

### 3.6  Errores — todo lo que puede salir mal

Internet es ruido. Los servidores se caen, las redes se cortan, las URLs
cambian. Tu scraper tiene que manejar todas estas situaciones sin explotar.

```python
try:
    resp = session.get("https://ejemplo.com", timeout=10)
    resp.raise_for_status()    # si status >= 400, lanza error
except requests.Timeout:
    logger.error("El servidor no respondió a tiempo")
except requests.ConnectionError:
    logger.error("No se pudo conectar (red caída, DNS, etc)")
except requests.HTTPError as e:
    logger.error(f"Error HTTP: {e}")
except requests.RequestException as e:
    logger.error(f"Error general: {e}")
```

| Excepción                    | Cuándo pasa                                        |
|:-----------------------------|:---------------------------------------------------|
| `requests.Timeout`           | Pasó el tiempo del `timeout` y el server no respondió |
| `requests.ConnectionError`   | No se pudo conectar (internet caída, DNS no resuelve) |
| `requests.HTTPError`         | La request llegó pero el server devolvió error (404, 500) |
| `requests.RequestException`  | **Todas las anteriores heredan de esta** — captura general |

> **Jerarquía de herencia:**
>
> ```
> BaseException
>  └── Exception
>       └── requests.RequestException          ← madre de todas
>            ├── requests.ConnectionError       ← no se pudo conectar
>            ├── requests.Timeout               ← timeout
>            └── requests.HTTPError             ← status >= 400
>                   └── se lanza con raise_for_status()
> ```

**`raise_for_status()`** es un método del objeto `resp`. Si `resp.status_code`
es 200, no pasa nada. Si es 400 o más, lanza la excepción correspondiente.

Esto evita que sigas procesando HTML basura cuando el servidor te devolvió
un error.

### 3.7  Timeout — SIEMPRE ponelo

```python
# MAL:
resp = requests.get("https://ejemplo.com")        # sin timeout
#       si el servidor se cuelga, tu scraper se cuelga para siempre

# BIEN:
resp = requests.get("https://ejemplo.com", timeout=10)
#                                          ^^^^^^^^
#                                          esperá máximo 10 segundos
```

Sin timeout, si el servidor tiene un problema y nunca responde, tu scraper
queda **colgado para siempre**. Con timeout, a los 10 segundos salta la
excepción `Timeout` y podés decidir qué hacer (reintentar, saltar, alertar).

### 3.8  Retry pattern — el patrón de reintentos

A veces falla por razones pasajeras (el servidor estaba ocupado, la red tuvo
un pico). En vez de fallar en el primer intento, **reintentás** con espera.

```python
from time import sleep       # sleep pausa el programa X segundos

def fetch_with_retry(session, url, retries=3):
    """
    Intenta obtener una URL. Si falla, reintenta hasta `retries` veces.
    Entre intentos, espera cada vez más (backoff exponencial: 1s, 2s, 4s).
    """
    for attempt in range(retries):                # intento 0, 1, 2
        try:
            resp = session.get(url, timeout=10)
            resp.raise_for_status()               # si status >= 400 → error
            return resp.text                      # si llegó acá, todo bien
        except requests.RequestException as e:
            logger.warning(f"Intento {attempt + 1} falló: {e}")
            if attempt == retries - 1:             # último intento
                raise                              # relanzá la excepción
            sleep(2 ** attempt)                    # 1s, 2s, 4s — backoff
    return None                                     # no llega nunca acá
```

| Intento | `attempt` | `2 ** attempt` | Espera |
|:--------|:----------|:---------------|:-------|
| 1       | 0         | `2 ** 0 = 1`   | 1s     |
| 2       | 1         | `2 ** 1 = 2`   | 2s     |
| 3       | 2         | `2 ** 2 = 4`   | 4s     |

El **backoff exponencial** es clave porque si el servidor está sobrecargado,
meterse de nuevo inmediatamente empeora las cosas. Esperando 1s, 2s, 4s, le
das tiempo para recuperarse.

---

## 4. 🍜  BeautifulSoup — de HTML crudo a datos útiles

📖 **In English:** BeautifulSoup converts raw HTML into a navigable tree. You can use CSS selectors or find() methods to locate elements and extract text or attributes from them.


### 4.1  ¿Qué significa "parsear"?

**Parsear** = tomar datos crudos (como HTML) y convertirlos en una estructura
que podés navegar y preguntar.

Pensalo así:

```
HTML crudo (string)  ───[BeautifulSoup]───▶  Árbol de nodos (soup)
"<html><body><h1>..."                       html
                                              └── body
                                                   └── h1 → "Título"
```

Sin BeautifulSoup, para extraer datos del HTML tendrías que usar **expresiones
regulares** — búsquedas de patrones en texto. Es posible pero:

- Frágil: un espacio de más y se rompe
- Ilegible: `r'<td[^>]*>([^<]*)</td>'` — ¿entendés qué hace eso?
- Inflexible: no podés preguntar "dame el padre de este elemento"

BeautifulSoup **parsea** el HTML y te da un objeto `soup` con métodos para
navegar el árbol.

```python
from bs4 import BeautifulSoup

html = "<html><body><h1>Título</h1><p>Texto</p></body></html>"
soup = BeautifulSoup(html, "html.parser")
#                    ^^^^   ^^^^^^^^^^^^
#                    │      └── el parser (el motor que lee el HTML)
#                    └── el HTML crudo
```

**El segundo argumento** es el parser. Los posibles:

| Parser            | Ventaja                        | Desventaja                   |
|:------------------|:-------------------------------|:-----------------------------|
| `"html.parser"`   | ✅ Viene con Python, no instala nada | Un poco más lento         |
| `"lxml"`          | ✅ Más rápido                   | ❌ Hay que instalarlo (`pip install lxml`) |
| `"html5lib"`      | ✅ Más tolerante con HTML roto  | ❌ Lentísimo, casi no se usa |

**Usá `"html.parser"` siempre.** Si después necesitás más velocidad, pasás a
`"lxml"`. Spoiler: para scraping de entrevista no vas a notar la diferencia.

### 4.2  Selectores CSS — cómo apuntar a los elementos

Los **selectores CSS** son un lenguaje para elegir elementos de un árbol HTML.
Son los mismos que usás en CSS para poner estilos.

#### Por tag

```python
soup.select("table")     # → todos los <table> que encuentre
soup.select("a")         # → todos los <a> (links)
soup.select("tr")        # → todas las filas de tabla
```

Devuelven una **lista** de elementos (aunque haya solo uno).

#### Por ID (con `#`)

```python
soup.select("#resultados")        # → el elemento con id="resultados"
soup.select("table#datos")        # → un <table> específico con id="datos"
```

Los ID son únicos en la página. Si hay dos elementos con el mismo ID, el HTML
es inválido pero BeautifulSoup te devuelve el primero.

#### Por clase (con `.`)

```python
soup.select(".fila")              # → todos los elementos con class="fila"
soup.select("tr.fila")            # → todos los <tr> con class="fila"
```

Una clase puede repetirse en varios elementos de la misma página. Un elemento
puede tener varias clases: `class="fila activo"`.

#### Anidados (con espacio)

```python
soup.select("table tr")           # → todos los <tr> DENTRO de un <table>
                                  #   (directos o no, da igual la profundidad)
```

El espacio significa "adentro de" sin importar cuán profundo.

#### Hijos directos (con `>`)

```python
soup.select("tbody > tr")         # → <tr> que son hijos DIRECTOS de <tbody>
                                  #   (no busca nietos ni más abajo)
```

#### Atributos (con `[]`)

```python
soup.select("[data-id]")                  # → elementos con el atributo data-id
soup.select("[href*='pagina']")           # → href CONTIENE "pagina"
soup.select("[href^='https']")            # → href EMPIEZA con "https"
soup.select("[href$='.pdf']")             # → href TERMINA con ".pdf"
soup.select("a[href*='pdf']")             # → <a> cuyo href contenga "pdf"
```

| Símbolo | Significado           | Ejemplo                     |
|:--------|:----------------------|:----------------------------|
| `*=`    | Contiene              | `[href*="pdf"]`             |
| `^=`    | Empieza con           | `[href^="https"]`           |
| `$=`    | Termina con           | `[href$=".pdf"]`            |

#### Primer elemento

```python
soup.select_one("h1")               # → el PRIMER <h1> que encuentre (o None)
```

**Diferencia clave:**

| Función           | Devuelve                          | Si no encuentra |
|:------------------|:----------------------------------|:----------------|
| `soup.select()`   | `list` (lista de elementos)       | `[]` (lista vacía) |
| `soup.select_one()`| `elemento` (un solo elemento)    | `None`           |

### 4.3  Extraer texto

Una vez que encontraste el elemento con un selector, querés el texto que contiene:

```python
elemento = soup.select_one("h1.titulo")

texto = elemento.get_text()               # "  Título de la página  \n"
texto = elemento.get_text(strip=True)      # "Título de la página" (sin espacios)

# Atajo (menos explícito):
texto = elemento.text                      # igual que get_text()
```

`strip=True` elimina espacios al principio y final, y saltos de línea alrededor
del texto. Es raro que NO quieras usarlo.

### 4.4  Extraer atributos

```python
link = soup.select_one("a.enlace")

url = link.get("href")        # → "https://..." — devuelve None si no existe ✅
url = link["href"]            # → igual, pero ERROR si no existe ❌
```

**Usá `.get()` siempre.** Si el atributo no existe, `.get()` devuelve `None`
tranquilamente. `link["href"]` explota con `KeyError`.

### 4.5  find / find_all — alternativas a selectores

CSS selectors son la forma moderna. Pero existe otra forma más vieja:

```python
# find_all = .select() — devuelve lista
soup.find_all("tr")                     # todos los <tr>
soup.find_all("tr", class_="fila")      # <tr class="fila">
soup.find_all("td", limit=10)           # primeros 10

# find = .select_one() — devuelve uno o None
soup.find("h1")                         # primer <h1>

# Navegar el árbol
td = soup.find("td")
td.find_parent("tr")                    # el <tr> que contiene a este <td>
td.find_next_sibling("td")              # el próximo <td> al mismo nivel
```

**¿Cuándo usar cuál?**

| Situación                       | Usá                               |
|:--------------------------------|:----------------------------------|
| Sabés CSS selectors             | `select()` / `select_one()` ✅    |
| Necesitás filtrar por atributos | `find_all()` o CSS selectors con `[]` |
| Navegar el árbol (padres, hermanos)| `find_parent()`, `find_next_sibling()` |

### 4.6  Ejemplo completo de extracción — explicado línea por línea

```python
def extraer_tabla(soup) -> list[dict]:
    """
    Toma un `soup` de BeautifulSoup, busca la tabla con id="resultados",
    y devuelve una lista de diccionarios.
    
    Ejemplo de retorno:
        [
            {"Nombre": "Leandro", "Edad": "30"},
            {"Nombre": "Ana",     "Edad": "25"},
        ]
    """
    # 1. Buscar la tabla
    tabla = soup.select_one("table#resultados")
    if not tabla:                    # si no encontró nada (None)
        return []                    # devolvé lista vacía, no explotes

    # 2. Extraer encabezados (th = table header)
    #    Acá usamos una LIST COMPREHENSION:
    #    [expresion for elemento in lista]
    #    Es como un bucle for pero en una línea.
    #    Por cada <th> dentro de <thead>, tomamos su texto.
    headers = [th.get_text(strip=True) for th in tabla.select("thead th")]

    # 3. Extraer filas
    rows = []
    for tr in tabla.select("tbody tr"):        # por cada <tr> en el cuerpo
        cells = [td.get_text(strip=True) for td in tr.select("td")]
        if cells:                               # si la fila no está vacía
            rows.append(dict(zip(headers, cells)))

    return rows
```

**Conceptos que aparecen acá y hay que entender:**

#### List comprehension

```python
headers = [th.get_text(strip=True) for th in tabla.select("thead th")]
```

Es una forma compacta de escribir un bucle. Esto:

```python
headers = []
for th in tabla.select("thead th"):
    headers.append(th.get_text(strip=True))
```

Es equivalente a esto con list comprehension:

```python
headers = [th.get_text(strip=True) for th in tabla.select("thead th")]
```

Partes de una list comprehension:

```
[  th.get_text(strip=True)    for     th      in    tabla.select("thead th")  ]
 │              │                        │              │
 │              │                        │              └── la lista que recorrés
 │              │                        └── el nombre de cada elemento
 │              └── qué hacés con cada elemento
 └── todo va entre corchetes porque querés una lista
```

#### `zip()`

```python
headers = ["Nombre", "Edad"]
cells   = ["Leandro", 30]

zip(headers, cells)     # → [("Nombre", "Leandro"), ("Edad", 30)]
```

`zip()` toma dos o más listas y las empareja elemento a elemento como un
cierro relámpago:

```
headers:  "Nombre"    "Edad"
              │          │
           ───┘──────────┘───
              │          │
cells:    "Leandro"    30
              │          │
              ▼          ▼
        ("Nombre",   ("Edad", 30)
         "Leandro")
```

#### `dict()` a partir de una lista de tuplas

```python
dict([("Nombre", "Leandro"), ("Edad", 30)])
# → {"Nombre": "Leandro", "Edad": 30}
```

El constructor `dict()` acepta una lista de tuplas (clave, valor) y las
convierte en un diccionario.

**Todo junto:**

```python
headers = ["Nombre", "Edad"]
cells   = ["Leandro", 30]

zip(headers, cells)                    # → [("Nombre", "Leandro"), ("Edad", 30)]
dict(zip(headers, cells))              # → {"Nombre": "Leandro", "Edad": 30}
rows.append(dict(zip(headers, cells))) # → rows = [{"Nombre": "Leandro", "Edad": 30}]
```

---

## 5. 🏗️  El scraper completo — clase profesional

📖 **In English:** A professional scraper class combines sessions, headers, parsing, validation, logging, and error handling into a reusable component. This is the production-ready pattern.


Acá juntamos todo en una **clase** (un molde para crear scrapers). Cada método
hace una cosa, y todo está conectado.

```python
import requests
from bs4 import BeautifulSoup
from time import sleep
from typing import Optional
import logging

logger = logging.getLogger(__name__)


class BoletinScraper:
    """
    Scraper de boletines oficiales.
    
    Cómo se usa:
        scraper = BoletinScraper("https://boletin.ejemplo.com")
        html = scraper.fetch("/listado")
        datos = scraper.parse_table(html, "table#resultados")
    """

    def __init__(self, base_url: str, headers: Optional[dict] = None):
        """
        Constructor: prepara todo para empezar a scrapear.
        
        Argumentos:
            base_url: la URL base del sitio (ej: "https://boletin.ejemplo.com")
            headers:  headers opcionales (si no se pasan, usa defaults)
        """
        self.base_url = base_url
        self.session = requests.Session()
        self.session.headers.update(headers or {
            "User-Agent":      "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
            "Accept-Language": "es-AR,es;q=0.9",
        })

    def validate_structure(self, soup, expected: dict) -> bool:
        """
        Verifica que la estructura del HTML sea la esperada.
        
        Argumentos:
            soup:     el objeto BeautifulSoup ya parseado
            expected: diccionario {selector: cantidad_esperada}
                      Ej: {"table#resultados": 1, "tr.fila": 20}
        
        Devuelve:
            True si todo coincide, False si algo cambió
        """
        for selector, expected_count in expected.items():
            found = len(soup.select(selector))
            if found != expected_count:
                logger.warning(
                    f"Selector '{selector}': esperaba {expected_count}, "
                    f"encontré {found}"
                )
                return False
        return True

    def fetch(self, path: str, retries: int = 3) -> Optional[str]:
        """
        Pide una página al servidor con reintentos y backoff.
        
        Argumentos:
            path:    la ruta (ej: "/listado?page=2")
            retries: cuántos reintentos antes de rendirse
        
        Devuelve:
            El HTML como string, o lanza excepción si falló todo
        """
        for attempt in range(retries):
            try:
                resp = self.session.get(
                    f"{self.base_url}{path}", timeout=30
                )
                resp.raise_for_status()
                return resp.text                                    # acá todo bien
            except requests.RequestException as e:
                logger.warning(f"Intento {attempt + 1} falló: {e}")
                if attempt == retries - 1:                          # último intento
                    raise                                           #   → que explote
                sleep(2 ** attempt)                                 #   → 1s, 2s, 4s
        return None                                                  # no llega nunca

    def parse_table(self, html: str, selector: str) -> list[dict]:
        """
        Extrae una tabla HTML a lista de diccionarios.
        
        Argumentos:
            html:     el HTML crudo (lo que devolvió fetch())
            selector: el selector CSS de la tabla (ej: "table#resultados")
        
        Devuelve:
            Lista de diccionarios, cada uno = una fila de la tabla
        """
        soup = BeautifulSoup(html, "html.parser")

        # Validar que la tabla existe antes de extraer
        expected = {selector: 1}
        if not self.validate_structure(soup, expected):
            logger.error(f"Estructura inesperada — el sitio cambió")
            return []                                               # no extraer basura

        tabla = soup.select_one(selector)
        if not tabla:
            logger.error(f"Selector '{selector}' no encontró la tabla")
            return []

        headers = [
            th.get_text(strip=True)
            for th in tabla.select("thead th")
        ]

        rows = []
        for tr in tabla.select("tbody tr"):
            cells = [
                td.get_text(strip=True)
                for td in tr.select("td")
            ]
            if cells:                                               # evita filas vacías
                rows.append(dict(zip(headers, cells)))

        logger.info(f"Extraídas {len(rows)} filas de '{selector}'")
        return rows
```

### Explicación de cada método

#### `__init__` (constructor)

Se ejecuta **una vez** cuando creás el scraper. Prepara todo:

```python
scraper = BoletinScraper("https://boletin.ejemplo.com")
#         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#         esto llama a __init__
```

- Guarda `base_url` para no repetirla después
- Crea una `Session` de requests (con headers realistas)
- `Optional[dict]` significa que `headers` puede ser un dict o `None`

#### `validate_structure()`

Antes de extraer datos, **validá que el HTML sea el esperado**. Si el sitio
cambió, mejor enterarse antes de extraer basura.

```python
# Uso:
expected = {
    "table#resultados": 1,     # espero 1 tabla con este id
    "tr.fila": 20,              # espero exactamente 20 filas
    "div.paginador": 1,         # espero 1 paginador
}
scraper.validate_structure(soup, expected)
```

#### `fetch()`

Pide una página. Si falla, reintenta con backoff. Si falla todo, relanza la
excepción (no la esconde — querés saber si algo está mal).

**Notá el type hint:** `-> Optional[str]` significa "devuelve un string o None".
Pero en realidad nunca devuelve None porque el `raise` final sale de la función.

#### `parse_table()`

Toma el HTML que devolvió `fetch()` y extrae una tabla.

**Flujo completo:**

```
fetch() → HTML crudo → BeautifulSoup → validate → extraer headers → extraer filas → list[dict]
```

---

## 6. 🕵️  Anti-detección — cómo no ser bloqueado

📖 **In English:** Websites use various techniques to detect bots: User-Agent checking, rate limiting, IP blocking, and JavaScript challenges. Mitigation includes realistic headers, request pacing, and proxy rotation.


### 6.1  ¿Por qué te bloquean?

Los sitios web no quieren que los scrapeen (o quieren limitarlo). Detectan bots
por varias señales:

| Señal                    | Cómo lo ven                                     |
|:-------------------------|:------------------------------------------------|
| **Frecuencia**           | 100 requests en 5 segundos = no sos humano       |
| **User-Agent**           | `python-requests/2.x` o vacío, no es un browser  |
| **Falta de headers**     | Sin `Accept-Language`, `Referer`, etc.           |
| **Patrón predecible**    | Siempre exactamente cada 2 segundos, sin variación |
| **IP**                   | Muchas requests desde la misma IP                |
| **TLS fingerprint**      | La biblioteca HTTP de Python deja una huella digital |

### 6.2  Qué podés hacer (de más fácil a más difícil)

#### User-Agent rotativo

```python
import random

USER_AGENTS = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36",
    "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
]

headers = {"User-Agent": random.choice(USER_AGENTS)}
```

#### Headers realistas

```python
headers = {
    "User-Agent":      "Mozilla/5.0...",
    "Accept":          "text/html,application/xhtml+xml",
    "Accept-Language": "es-AR,es;q=0.9,en;q=0.8",
    "Referer":         "https://google.com",
}
```

#### Random delays con jitter

```python
from time import sleep
import random

sleep(random.uniform(1, 3))       # entre 1 y 3 segundos (random)
sleep(random.uniform(0.5, 1.5))   # más corto pero con variación
```

**`random.uniform(a, b)`** devuelve un número decimal aleatorio entre `a` y `b`.
`sleep(segundos)` pausa el programa esa cantidad de segundos.

#### Proxies (cuando una IP no alcanza)

```python
proxies = {
    "http":  "http://proxy1:8080",
    "https": "http://proxy1:8080",
}
resp = session.get(url, proxies=proxies, timeout=10)
```

### 6.3  Si el sitio usa JavaScript

A veces el HTML que recibís no tiene los datos. El sitio manda un HTML vacío
y después JavaScript carga los datos. Lo ves con F12 ("Elements"), pero NO
está en "Ver código fuente" ni en `resp.text`.

| Solución                    | Cuándo usarla                                          |
|:----------------------------|:-------------------------------------------------------|
| **Playwright**              | Sitios con JS pesado, SPAs (React, Vue)                |
| **Selenium**                | Lo mismo pero más viejo y lento, evitarlo si se puede   |
| **requests + API oculta**   | Si descubrís que la página llama una API interna        |

**Antes de instalar un browser, revisá la pestaña Network (F12).** Muchas
páginas cargan un JSON de una API y lo renderizan con JS. Si encontrás esa
URL de API, podés pegarle directo con `requests` sin browser.

---

## 7. 📝  Logging — el sistema de registro profesional

📖 **In English:** Professional logging replaces print() statements. Use Python's logging module with structured output, different severity levels, and log rotation for production scrapers.


### 7.1  ¿Por qué logging y no `print`?

`print()` manda texto a la consola y listo. **Logging** es un sistema completo:

| `print()`                               | `logging`                                    |
|:----------------------------------------|:---------------------------------------------|
| Solo sale a consola                     | Podés mandar a consola, archivo, o ambos      |
| No tiene niveles                        | `debug`, `info`, `warning`, `error`, `critical` |
| No se puede filtrar                     | Configurás qué nivel mostrar                  |
| No tiene formato consistente            | Configurás formato (fecha, nivel, módulo)     |
| No se puede silenciar en producción     | Subís el nivel a `WARNING` y los `info` no salen |

### 7.2  Configuración básica

```python
import logging

# Una sola vez al inicio del programa
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

# En cada archivo, al principio:
logger = logging.getLogger(__name__)
```

**¿Qué es `__name__`?** Es una variable que Python crea automáticamente en
cada archivo. Su valor es el nombre del módulo:

| Archivo              | `__name__` vale         |
|:---------------------|:------------------------|
| `scraper/boletin.py` | `"scraper.boletin"`     |
| `main.py` (corrido directo) | `"__main__"`     |

Entonces `logging.getLogger(__name__)` crea un logger con el nombre del
módulo, para que en los logs sepas **qué archivo** generó el mensaje.

### 7.3  Niveles

```python
logger.debug("Detalle fino de desarrollo")        # no se muestra en INFO
logger.info("Procesando página 5")                 # se muestra
logger.warning("Selector no encontró la tabla")    # se muestra
logger.error("Error de conexión: timeout")         # se muestra
logger.critical("La base de datos no responde")     # se muestra
```

| Nivel     | Valor | Cuándo usarlo                                           |
|:----------|:------|:--------------------------------------------------------|
| `DEBUG`   | 10    | Desarrollo — _"entré a la función con X=5"_              |
| `INFO`    | 20    | Normal — _"procesando página 3"_, _"extraje 50 filas"_   |
| `WARNING` | 30    | Algo raro pero seguimos — _"selector inesperado"_        |
| `ERROR`   | 40    | Se rompió algo — _"no se pudo conectar"_                 |
| `CRITICAL`| 50    | Todo mal — _"la base de datos no responde"_              |

Si configurás `level=logging.INFO`, solo ves mensajes de nivel `INFO` y
superiores (INFO, WARNING, ERROR, CRITICAL). Los `DEBUG` se ocultan.

### 7.4  Output esperado

```
2026-07-06 14:30:22 [INFO]    scraper.boletin: Procesando página 5
2026-07-06 14:30:25 [WARNING] scraper.boletin: Selector no encontró la tabla
2026-07-06 14:30:27 [ERROR]   scraper.boletin: Error de conexión: timeout
```

Cada línea tiene: fecha | hora | nivel | módulo | mensaje.

En producción, esto se puede mandar a Datadog, Grafana, o un archivo, y podés
buscar "ERROR" para encontrar problemas.

---

## 8. 💾  Guardar HTML crudo (el flight recorder)

📖 **In English:** The flight recorder saves raw HTML when an error occurs. This allows you to debug structural changes without re-scraping the source. It's an essential debugging tool.


Antes de parsear, **guardá el HTML que recibiste**. Si algo sale mal, tenés la
evidencia para debuggear.

```python
import os
from datetime import datetime

def save_raw_html(html: str, output_dir: str = "raw_html"):
    """
    Guarda el HTML crudo en un archivo con timestamp.
    
    Después podés abrir el archivo en el navegador y ver exactamente
    lo que recibió tu scraper.
    """
    os.makedirs(output_dir, exist_ok=True)                       # crea la carpeta si no existe
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")         # ej: "20260706_143022"
    filename = f"{output_dir}/{timestamp}.html"
    
    with open(filename, "w", encoding="utf-8") as f:             # abre el archivo para escribir
        f.write(html)                                             # escribe el HTML
    
    logger.info(f"HTML guardado en {filename}")
```

**`os.makedirs(exist_ok=True)`** = creá la carpeta. Si ya existe, no explotes.

**`datetime.now().strftime(...)`** = tomá la fecha/hora actual y formateala
como string. `%Y` = año, `%m` = mes, `%d` = día, `%H` = hora, `%M` = minuto,
`%S` = segundo. Resultado: `20260706_143022`.

**`with open(...) as f:`** = abrí el archivo para escritura, y cuando termine
el bloque, cerrarlo automáticamente. No necesitás `f.close()`.

---

## 9. 📑  Paginación — scrapear múltiples páginas

📖 **In English:** Pagination allows scraping multiple pages of results. Common patterns include URL query parameters, page numbers in paths, and infinite scroll via API calls.


Rara vez los datos están en una sola página. Casi siempre hay varias.

### Tipo 1: links "Siguiente"

```python
def scrapear_todo(session, url_inicial):
    url = url_inicial
    while url:                                                   # mientras haya URL
        logger.info(f"Scrapeando {url}")
        resp = session.get(url, timeout=10)
        soup = BeautifulSoup(resp.text, "html.parser")

        extraer_datos(soup)                                       # tu lógica de extracción

        # Buscar el link "siguiente"
        next_link = soup.select_one("a.siguiente")
        url = next_link.get("href") if next_link else None        # si no hay más, url = None → sale del while
```

### Tipo 2: páginas por número

```python
def scrapear_rango(session, base_url, start=1, end=50):
    for page in range(start, end + 1):
        url = f"{base_url}?page={page}"
        logger.info(f"Scrapeando página {page}")
        resp = session.get(url, timeout=10)
        soup = BeautifulSoup(resp.text, "html.parser")
        extraer_datos(soup)
        sleep(random.uniform(1, 3))                               # esperar entre páginas
```

---

## 10. ⚠️  Manejo de cambios estructurales — el talón de Aquiles del scraping

📖 **In English:** Websites change structure unexpectedly. Validate the DOM structure before extracting data, use resilient selectors (IDs over positions), and alert when the structure deviates from expectations.


### 10.1  El problema

Los sitios web cambian. Un nuevo diseño, una actualización, y tu scraper deja
de encontrar los datos. El problema es que **no se rompe con error** — devuelve
una lista vacía y nadie se da cuenta.

```
Sitio antes:   <table id="resultados">  <tr><td>Dato</td></tr>
Sitio después: <div class="nuevo">       <td>ya no está acá</td></div>

Tu scraper:    soup.select("table#resultados") → [] (vacío)
               nadie se entera porque no hay error
```

### 10.2  La solución: validar antes de extraer

```python
def validate_structure(soup, expected: dict) -> bool:
    """Verifica que la estructura HTML siga siendo la esperada."""
    for selector, expected_count in expected.items():
        found = len(soup.select(selector))
        if found != expected_count:
            logger.warning(
                f"Selector '{selector}': esperaba {expected_count}, "
                f"encontré {found}"
            )
            return False
    return True
```

### 10.3  Cómo se usa en la práctica

```python
# Antes de extraer datos, definís lo que esperás ver
expected = {
    "table#resultados": 1,       # → 1 tabla con id="resultados"
    "tr.fila-dato": 50,          # → exactamente 50 filas con clase "fila-dato"
    "div.paginador": 1,          # → 1 div con clase "paginador"
}

if not validate_structure(soup, expected):
    logger.error("Estructura inesperada — el sitio cambió")
    save_raw_html(str(soup))     # guardar evidencia para debuggear
    return []                    # devolver vacío en vez de datos corruptos

# Recién acá extraés con confianza
tabla = soup.select_one("table#resultados")
```

### 10.4  Cuadro de selectores por estabilidad

| Estabilidad                         | Tipo          | Ejemplo                          |
|:------------------------------------|:--------------|:---------------------------------|
| ✅ **Más estable — no cambia nunca** | ID            | `#resultados`                    |
| ✅ **Muy estable — lo define el dev**| Atributo data | `[data-reporte="sanciones"]`    |
| ⚠️  Media — puede cambiar           | Clase         | `.tabla-datos`                   |
| ❓  Baja — cualquier cambio la rompe| Posición      | `div > table:nth-child(3)`       |
| ❌  **No usar** (muy genérico)       | Tag solo      | `table`, `div`                   |

### 10.5  Estrategias ante diferentes cambios

| Situación                         | Qué hacés                                    |
|:----------------------------------|:---------------------------------------------|
| Apareció un `div` nuevo alrededor | Ajustar el selector (subir un nivel)          |
| Cambiaron los IDs                 | Buscar por atributo `data-*` o por relación   |
| Cambiaron las clases              | Usar selectores más genéricos                 |
| Rediseño completo del sitio       | Rehacer los selectores desde F12              |
| Ahora carga con JS                | Pasarse a Playwright o buscar API oculta      |

---

## 11. 🎯  Resumen — el orden de las cosas en un scraper

📖 **In English:** The scraping workflow follows a consistent order: configure logging, create a session, fetch the URL, save raw HTML, parse with BeautifulSoup, validate structure, extract data, and log the result.


```
 1. CONFIGURAR logging               → logging.basicConfig(...)
 2. CREAR sesión con headers         → requests.Session()
 3. FETCH: pedir la página           → session.get(url, timeout=10)
 4. GUARDAR: HTML crudo               → save_raw_html(resp.text)
 5. PARSEAR: convertir a árbol        → BeautifulSoup(html, "html.parser")
 6. VALIDAR: estructura esperada      → validate_structure(soup, expected)
 7. EXTRAER: sacar los datos          → soup.select(), .get_text()
 8. LOGUEAR: resultado                → logger.info("50 filas extraídas")
```

Cada paso atrapa un tipo de error distinto. Si respetás el orden, ningún fallo
te agarra desprevenido:

| Paso          | Atrapa este tipo de error                          |
|:--------------|:---------------------------------------------------|
| Timeout+retry | Servidor caído o lento                              |
| Guardar HTML  | Poder debuggear después de un fallo                  |
| Validar       | Sitio rediseñado (cambio estructural)                |
| Extraer       | Datos mal formateados                                |
| Loggear       | Poder rastrear qué pasó en cada ejecución             |

```mermaid
graph LR
URL[URL] --> Fetch[requests.get]
Fetch --> HTML[HTML crudo]
Fetch -->|timeout/error| Retry[Reintento<br/>backoff exp.]
HTML --> Soup[BeautifulSoup]
HTML --> Flight[💾 Flight Recorder]
Flight --> Store[(HTML guardado)]
Soup --> Validate[Validar estructura]
Validate -->|match| Extract[Extraer datos]
Validate -->|no match| Alert[⚠️ Alerta<br/>cambio estructural]
Extract --> Log[📝 logging]
Log --> DB[(SQL Server)]

style Fetch fill:#4A90D9,color:#fff
style Soup fill:#7B68EE,color:#fff
style Validate fill:#E8A838,color:#fff
style Alert fill:#E85A5A,color:#fff
style Flight fill:#50B86C,color:#fff
```

---

## 💡  Lo que suma puntos en la entrevista

| Decí esto...                                         | Muestra que...                                      |
|:-----------------------------------------------------|:----------------------------------------------------|
| _"Guardo el HTML crudo cuando falla — es el flight recorder"_ | Tenés experiencia real con debugging de scrapers |
| _"Uso logging estructurado, no prints"_                | Tenés criterio profesional                          |
| _"Valido la estructura antes de extraer"_              | Pensás en los bordes, no solo en el camino feliz    |
| _"Type hints en todo"_                               | Escribís código mantenible                          |
| _"Session de requests, no requests sueltos"_          | Sabés optimizar y mantener cookies                  |
| _"Backoff exponencial en los reintentos"_              | Entendés de sistemas, no solo de sintaxis           |
| _"Si el sitio usa JS, primero reviso la pestaña Network antes de instalar un browser"_ | Tenés criterio, no aplicás la misma receta siempre |

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
| --------- | --------- | --------- |
| request | solicitud | HTTP request to fetch a page |
| response | respuesta | server response with HTML |
| parse | parsear / analizar | parse HTML with BeautifulSoup |
| selector | selector | CSS selector to find elements |
| extract | extraer | extract data from HTML nodes |
| retry | reintentar | retry with exponential backoff |
| pagination | paginación | iterate through paginated results |
| fingerprint | huella digital | browser fingerprint for anti-detection |
