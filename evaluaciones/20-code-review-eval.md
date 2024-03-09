# 🔍 Evaluación: Code Review como Senior

> **Tipo:** Code Review Simulado
> **Duración estimada:** 30-45 minutos
> **Evalúa:** Capacidad de identificar bugs, problemas de diseño, seguridad, performance, y mantenibilidad en código ajeno
> **Modalidad:** Revisá el PR como si fuera de un compañero. Escribí tus comments como los harías en GitHub.

---

## 📋 Instrucciones

Te presentamos un Pull Request con cambios para un scraper de boletines oficiales. Revisalo como si fueras el Senior del equipo.

**Tu tarea:**

1. Leé el código completo (no solo el diff — entendé el contexto)
2. Identificá todos los issues que encuentres (bugs, seguridad, performance, mantenibilidad, diseño)
3. Escribí tus comments como si estuvieras haciendo code review en GitHub
4. Al final, decidí: ✅ Approve, 🔄 Changes Requested, o ❌ Close

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Bugs encontrados | 30% | ¿Encontraste los errores funcionales? |
| Seguridad | 20% | ¿Detectaste problemas de seguridad? |
| Performance | 15% | ¿Identificaste problemas de performance? |
| Mantenibilidad | 15% | ¿Señalaste código difícil de mantener? |
| Comunicación | 20% | ¿Tus comments son claros, específicos y constructivos? |

---

## 📝 El PR: "Agregar scraper para nuevo boletín oficial"

```python
"""Scraper para el nuevo Boletín Oficial de la Provincia.

Extrae información de contrataciones públicas y la inserta en SQL Server.
"""
import requests
from bs4 import BeautifulSoup
import pyodbc
from datetime import datetime
import json

# Config
DB_CONN = "DRIVER={ODBC Driver 18 for SQL Server};SERVER=prod-db;DATABASE=ScrapingDB;UID=sa;PWD=Password123!"
SOURCES_URL = "https://boletin.ejemplo.gob.ar/contrataciones"

def get_sources():
    """Obtiene la lista de URLs de contrataciones del día."""
    resp = requests.get(SOURCES_URL)
    soup = BeautifulSoup(resp.text, 'html.parser')
    urls = []
    for link in soup.find_all('a', href=True):
        if 'contratacion' in link['href']:
            urls.append(link['href'])
    return urls


def scrape_detail(url):
    """Scrapea una contratación individual."""
    resp = requests.get(url)
    resp.encoding = 'utf-8'
    soup = BeautifulSoup(resp.text, 'html.parser')

    try:
        title = soup.find('h1', class_='titulo-contratacion').text.strip()
    except:
        title = ''

    try:
        amount = soup.find('span', class_='monto').text.strip()
        amount = float(amount.replace('$', '').replace('.', '').replace(',', '.'))
    except:
        amount = 0.0

    try:
        date = soup.find('span', class_='fecha').text.strip()
        date = datetime.strptime(date, '%d/%m/%Y').date()
    except:
        date = None

    try:
        description = soup.find('div', class_='descripcion').text.strip()
    except:
        description = ''

    return {
        'url': url,
        'titulo': title,
        'monto': amount,
        'fecha': date,
        'descripcion': description,
        'scraped_at': datetime.now().isoformat()
    }


def insert_into_db(data):
    """Inserta o actualiza una contratación en la DB."""
    conn = pyodbc.connect(DB_CONN)
    cursor = conn.cursor()

    sql = """
    MERGE INTO Contrataciones AS target
    USING (SELECT ? AS url, ? AS titulo, ? AS monto, ? AS fecha, ? AS descripcion, ? AS scraped_at) AS source
    ON target.url = source.url
    WHEN MATCHED THEN
        UPDATE SET titulo = source.titulo, monto = source.monto, fecha = source.fecha,
                   descripcion = source.descripcion, scraped_at = source.scraped_at
    WHEN NOT MATCHED THEN
        INSERT (url, titulo, monto, fecha, descripcion, scraped_at)
        VALUES (source.url, source.titulo, source.monto, source.fecha, source.descripcion, source.scraped_at);
    """

    cursor.execute(sql, data['url'], data['titulo'], data['monto'], data['fecha'], data['descripcion'], data['scraped_at'])
    conn.commit()
    cursor.close()
    conn.close()


def main():
    """Función principal del scraper."""
    print(f"[{datetime.now()}] Iniciando scraper de contrataciones...")

    urls = get_sources()
    print(f"  Encontradas {len(urls)} contrataciones")

    for i, url in enumerate(urls):
        print(f"  [{i+1}/{len(urls)}] Procesando: {url}")

        try:
            data = scrape_detail(url)
            insert_into_db(data)
            print(f"    ✅ Insertado: {data['titulo']}")
        except Exception as e:
            print(f"    ❌ Error: {e}")
            # Si falla una contratación, seguimos con la siguiente
            continue

    print(f"[{datetime.now()}] Scraper completado.")


if __name__ == '__main__':
    main()
```

---

## 📋 Checklist de issues (para vos)

Usá esta checklist para asegurarte de no saltearte nada. NO es parte del review que entregás — es tu guía interna.

### Bugs y errores funcionales

- [ ] ¿Hay errores de lógica?
- [ ] ¿Hay errores de sintaxis o tipos?
- [ ] ¿Hay edge cases no manejados?

### Seguridad

- [ ] ¿Hay secrets hardcodeados?
- [ ] ¿SQL injection posible?
- [ ] ¿Input validation?
- [ ] ¿Exposición de información sensible?

### Performance

- [ ] ¿Hay N+1 queries?
- [ ] ¿Conexiones a DB sin pool?
- [ ] ¿Requests HTTP sin timeout, sin retry, sin session?

### Mantenibilidad

- [ ] ¿Código duplicado?
- [ ] ¿Nombres claros?
- [ ] ¿Separación de responsabilidades?
- [ ] ¿Código muerto o comentado?
- [ ] ¿Type hints?

### Operaciones

- [ ] ¿Logging suficiente?
- [ ] ¿Manejo de errores?
- [ ] ¿Métrica de éxito/fallo?
- [ ] ¿Healthcheck?

---

## 🧠 Hoja de respuestas (para después de tu review)

Acá están los issues que deberías haber encontrado. Revisá después de hacer tu review.

<details>
<summary>🟢 Issues de Bug (no mirar hasta terminar tu review)</summary>

### Bug 1 — URLs relativas vs absolutas

`get_sources()` devuelve URLs como `/contratacion/123` pero `scrape_detail()` las usa directamente en `requests.get(url)`. Si la base URL no coincide, va a fallar o scrapear la página incorrecta.

**Fix:** Usar `urllib.parse.urljoin(SOURCES_URL, link['href'])`.

### Bug 2 — Sin timeout en HTTP requests

`requests.get(url)` sin timeout. Si la fuente tarda 30 minutos en responder, el scraper se cuelga.

**Fix:** `requests.get(url, timeout=30)`.

### Bug 3 — parseo de monto frágil

`float(amount.replace('$', '').replace('.', '').replace(',', '.'))` asume formato argentino ($1.234,56). Si el formato cambia, crashea sin información útil.

**Fix:** Usar una función dedicada con manejo de errores y logging del valor original.

### Bug 4 — Sin manejo de rate limiting (429)

Si la fuente responde 429, el scraper crashea sin retry ni backoff.

**Fix:** Agregar manejo de HTTP 429 con retry exponencial.
</details>

<details>
<summary>🔴 Issues de Seguridad</summary>

### Security 1 — Credenciales hardcodeadas

`DB_CONN = "DRIVER=...;UID=sa;PWD=Password123!"` en el código. Esto es gravísimo.

**Fix:** Usar variables de entorno o un secret manager.

### Security 2 — SQL injection potencial

Los valores se pasan como parámetros (bien), pero el MERGE no maneja adecuadamente la inyección si algún campo contiene SQL malicioso. En este caso los parámetros están escapados por pyodbc, así que es bajo riesgo, pero el resto del código sugiere que el autor no es consciente de seguridad.

### Security 3 — Input sin validar

Los datos scrapeados se insertan directamente sin validación. Si una fuente comprometida devuelve HTML con contenido malicioso, se inserta tal cual.

### Security 4 — Usuario 'sa' con password en texto plano

No solo hardcodeado, sino que usa el usuario administrador del SQL Server.
</details>

<details>
<summary>🟡 Issues de Performance</summary>

### Perf 1 — Sin Session HTTP

Cada `requests.get()` crea una nueva conexión. Debería reutilizar una `requests.Session()` para connection pooling y reuso de cookies.

### Perf 2 — Sin pool de conexiones a DB

`insert_into_db()` abre y cierra una conexión por cada inserción. Para 100 contrataciones, son 100 conexiones abiertas/cerradas.

**Fix:** Usar connection pool (SQLAlchemy o pyodbc pool).

### Perf 3 — Sin batch inserts

Cada contratación es un INSERT individual. Podría hacer batch inserts de a 50-100 registros.

### Perf 4 — Print en vez de logging estructurado

Los prints no son buscables ni filtrables. En producción necesitás logs estructurados.
</details>

<details>
<summary>🔵 Issues de Mantenibilidad</summary>

### Maint 1 — Sin type hints

Ninguna función tiene type hints. En un código de producción Senior, esto es inaceptable.

### Maint 2 — Función monolítica scrape_detail

Todo el parsing está en una función: HTTP request, parsing HTML, transformación. Debería estar separado.

### Maint 3 — Selectors hardcodeados sin fallback

`.titulo-contratacion`, `.monto`, `.fecha`, `.descripcion` — si el HTML cambia, crashea o devuelve datos vacíos sin alerta.

**Fix:** Agregar validación + logging cuando un selector no encuentra match.

### Maint 4 — Variables en español mezclado con código en inglés

`titulo`, `monto`, `descripcion` en las claves del dict. No es un error, pero inconsistente con el código en inglés.

### Maint 5 — Sin tests

Cero tests. No hay unit tests, integration tests, ni siquiera un assert.
</details>

<details>
<summary>🟠 Issues Operativos</summary>

### Ops 1 — Sin logging estructurado

Prints con f-strings no son reemplazo de logging. En producción necesitás: timestamp, level, module, request_id.

### Ops 2 — Sin métricas

No hay métricas de: contrataciones scrapeadas, tasa de éxito, duración, errores por fuente.

### Ops 3 — Sin healthcheck

No hay endpoint `/health` para que el orquestador sepa si el scraper está vivo.

### Ops 4 — Error "silencioso"

`except Exception as e: print(f"Error: {e}")` traga el traceback. En producción necesitás `logger.exception()` para tener el stack trace completo.
</details>

---

## ✅ Decisión final

Basado en los issues encontrados, mi decisión es:

- [ ] **Approve** — El PR está bien, solo comentarios menores
- [ ] **Changes Requested** — Hay issues que deben resolverse antes de mergear
- [ ] **Close** — El PR tiene problemas fundamentales que requieren rediseño

---

## 📊 Rúbrica de autoevaluación

| Nivel | Issues encontrados | Calidad de comentarios |
| :------ | :------------------- | :----------------------- |
| 🟢 **Senior** | 8+ issues (incluyendo seguridad y operaciones) | Comentarios específicos, con sugerencia de fix, tono constructivo |
| 🟡 **Mid** | 4-7 issues (mayormente bugs y performance) | Comentarios correctos pero podrían ser más específicos |
| 🔴 **Junior** | 1-3 issues (solo bugs obvios) | Comentarios vagos o poco accionables |

---

*Esta evaluación complementa la teoría de Code Review (13-leadership-skills.md) y las skills técnicas del stack.*
