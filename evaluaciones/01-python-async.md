# 📝 Evaluación 1 — Python Asyncio + Concurrencia

> **Temas:** asyncio, event loop, corrutinas, gather, Semaphore, retry con backoff
> **Semana:** 2-3
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes. Respondé en hoja aparte o documento.

---

## Instrucciones

- Tenés **30 minutos** exactos (poné timer)
- **Sin ayuda externa**: No AI, no Google, no apuntes, no documentación
- Respondé en un documento aparte o en papel
- Al terminar, corregí con la clave de respuestas (sección 7)
- Cada respuesta vale los puntos indicados
- Aprox: 70+ pts = ✅ , 50-69 = 🟡 , < 50 = 🔴 (repetí)

---

## 1. Verdadero/Falso (15 pts — 5 pts c/u)

Marcá V o F. Si es Falso, justificá por qué en 1-2 oraciones.

**1.1** `asyncio.gather()` ejecuta varias corrutinas en paralelo real (multiprocesamiento).
V / F — Justificación:

**1.2** Usar `asyncio.to_thread()` permite ejecutar código bloqueante (como pyodbc) sin bloquear el event loop.
V / F — Justificación:

**1.3** Si una corrutina lanza una excepción dentro de `asyncio.gather()`, las demás corrutinas se cancelan automáticamente.
V / F — Justificación:

---

## 2. Multiple Choice (25 pts — 5 pts c/u)

**2.1** ¿Cuál es el propósito de `asyncio.Semaphore` en un scraper async?

- a) Limitar la cantidad de URLs que se pueden almacenar en memoria
- b) Limitar la concurrencia máxima a un recurso compartido (ej: un dominio)
- c) Acelerar las requests HTTP usando caché
- d) Prevenir deadlocks en el event loop

**2.2** ¿Cuál es la diferencia entre `asyncio.gather()` y `asyncio.create_task()`?

- a) gather ejecuta en serie, create_task en paralelo
- b) gather espera a que todas terminen y devuelve resultados, create_task lanza en background sin esperar
- c) gather es para I/O-bound, create_task para CPU-bound
- d) No hay diferencia, son alias

**2.3** ¿Qué significa que el GIL (Global Interpreter Lock) NO afecta a asyncio?

- a) Porque asyncio usa threads nativos del sistema operativo
- b) Porque asyncio usa multiprocesamiento en lugar de threads
- c) Porque asyncio usa cooperación (corrutinas) en un solo thread, no compite por el GIL
- d) Porque Python 3.12 eliminó el GIL

**2.4** ¿Cuándo usarías `asyncio.wait()` en vez de `asyncio.gather()`?

- a) Cuando querés cancelar todas las tareas si una falla
- b) Cuando necesitás control fino sobre el timeout y la recolección de tareas completadas vs pendientes
- c) wait es más rápido que gather
- d) Nunca, gather es siempre superior

**2.5** En un scraper async, si una request HTTP tarda 30 segundos (timeout), ¿qué pasa con el event loop?

- a) Todo el event loop se bloquea hasta que la request termine
- b) Solo esa corrutina se bloquea, el event loop sigue ejecutando otras corrutinas
- c) Python crashea con TimeoutError
- d) La request se cancela automáticamente a los 5 segundos

---

## 3. Completar código (25 pts)

Completá el siguiente scraper async. Las partes faltantes están marcadas con `___`.

```python
import asyncio
import httpx
from typing import List, Dict

class AsyncScraper:
    def __init__(self, max_concurrency: int = 10):
        self.semaphore = asyncio.Semaphore(___)
        # (A) Completar: crear semáforo con max_concurrency
    
    async def fetch(self, url: str) -> Dict:
        async with self.semaphore:
            # (B) Completar: implementar retry con backoff exponencial
            # 3 intentos, backoff: 1s, 2s, 4s
            # Usar httpx.AsyncClient
            ___  # Implementar retry logic aquí

    async def scrape_many(self, urls: List[str]) -> List[Dict]:
        # (C) Completar: crear tareas con gather y manejas excepciones
        # Si una URL falla, devolver {"url": url, "error": str(error)}
        ___  # Implementar gather con manejo de errores
```

**Preguntas adicionales:**

- (D) ¿Por qué es importante el `async with self.semaphore` en lugar de usar el semáforo sin context manager? (5 pts)
- (E) ¿Qué ventaja tiene httpx sobre requests para este scraper? (5 pts)

---

## 4. Pregunta conceptual (20 pts)

Explicá como si estuvieras en una entrevista Senior:

**"Tu scraper procesa 500 URLs por minuto pero necesitás 5000. El bottleneck es I/O-bound (esperar respuestas HTTP). ¿Cómo lo resolvés? Mencioná específicamente: asyncio, Semaphore, retry con backoff, y por qué no usás multiprocessing."**

Tu respuesta debe ocupar 1-2 párrafos y mostrar **trade-offs**.

---

## 5. Pregunta de debugging (15 pts)

Este código tiene 3 errores. Encontralos y corregilos.

```python
import asyncio
import httpx

async def fetch_url(url):
    async with httpx.AsyncClient() as client:
        response = await client.get(url, timeout=10)
        return response.json()

async def main():
    urls = ["https://api.example.com/1", "https://api.example.com/2"]
    results = []
    for url in urls:
        result = asyncio.run(fetch_url(url))  # Error 1
        results.append(result)
    return results

# Error 2 (conceptual):
# ¿Qué problema de performance tiene este código si las URLs fueran 100?

# Error 3:
# ¿Qué falta para manejar errores de red correctamente?
```

---

## 6. Clave de respuestas (no mirar hasta terminar)

### 1. Verdadero/Falso

**1.1** **Falso.** asyncio.gather ejecuta corrutinas de forma **concurrente** (cooperativa en un solo thread), no en paralelo real. Para paralelismo real se necesita multiprocessing. Las corrutinas colaboran cediendo el control en cada `await`.

**1.2** **Verdadero.** `asyncio.to_thread()` ejecuta código bloqueante en un thread separado del thread pool, permitiendo que el event loop continúe ejecutando otras corrutinas mientras tanto.

**1.3** **Falso.** Por defecto, `gather()` propaga la excepción pero **no** cancela las demás corrutinas automáticamente. Las otras tareas siguen ejecutándose. Para cancelar, hay que usar `return_exceptions=True` o manejar manualmente con `asyncio.wait()`.

### 2. Multiple Choice

**2.1:** **b** — Semaphore limita la concurrencia máxima a un recurso compartido. En scraping se usa para no saturar un dominio con demasiadas requests simultáneas.

**2.2:** **b** — `gather` espera a que todas las tareas terminen y devuelve resultados ordenados. `create_task` lanza la tarea en background y devuelve un Task object que podés await más tarde.

**2.3:** **c** — asyncio es single-threaded con cooperación voluntaria (await points). Como solo un thread ejecuta Python bytecode a la vez, el GIL no es un factor limitante. No hay competencia por el GIL porque no hay threads compitiendo.

**2.4:** **b** — `asyncio.wait()` permite usar FIRST_COMPLETED, FIRST_EXCEPTION, ALL_COMPLETED, y te devuelve conjuntos separados de done/pending. Útil para control fino de timeouts y cancelación.

**2.5:** **b** — Solo esa corrutina se bloquea en el `await`. El event loop salta a ejecutar otra corrutina que esté lista. Por eso asyncio es eficiente para I/O-bound.

### 3. Completar código

**(A)** `self.semaphore = asyncio.Semaphore(max_concurrency)`

**(B)**

```python
async def fetch(self, url: str) -> Dict:
    for attempt in range(3):
        try:
            async with self.semaphore:
                async with httpx.AsyncClient(timeout=30) as client:
                    resp = await client.get(url)
                    resp.raise_for_status()
                    return resp.json()
        except Exception as e:
            if attempt == 2:  # Último intento
                return {"url": url, "error": str(e)}
            await asyncio.sleep(2 ** attempt)  # 1s, 2s, 4s
```

**(C)**

```python
async def scrape_many(self, urls: List[str]) -> List[Dict]:
    tasks = [self.fetch(url) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return [
        {"url": url, "error": str(r)} if isinstance(r, Exception) else r
        for url, r in zip(urls, results)
    ]
```

**(D)** El context manager (`async with`) asegura que el semáforo se libere incluso si hay una excepción. Sin `async with`, una excepción antes de `semaphore.release()` dejaría el semáforo adquirido para siempre, causando deadlock.

**(E)** httpx soporta async nativo, API similar a requests (familiar), HTTP/2, timeouts por request, y mejor manejo de conexiones. requests es síncrono y bloquea el event loop.

### 4. Pregunta conceptual

**Respuesta modelo (nivel Senior):**

"El bottleneck es I/O-bound, así que asyncio es la herramienta correcta. Primero, convierto el scraper a async usando httpx. Segundo, implemento un Semaphore(50) para limitar concurrencia sin saturar los servidores target. Tercero, agrego retry con backoff exponencial (1s, 2s, 4s) para manejar rate limiting y errores transitorios. No uso multiprocessing porque el problema es de espera de red, no de cómputo — el GIL no afecta asyncio porque estamos en un solo thread con cooperación. Con estas mejoras paso de 500 a ~5000 URLs/minuto. El trade-off: más concurrencia puede ser contraproducente si el servidor target rate-limea — necesito monitorear HTTP 429 y ajustar el semáforo dinámicamente."

### 5. Debugging

**Error 1:** Llamar `asyncio.run()` dentro de una función async que ya tiene un event loop running. `asyncio.run()` crea un nuevo event loop. La solución es usar `await fetch_url(url)` directamente.

**Error 2:** Las URLs se procesan secuencialmente (una atrás de otra) en lugar de concurrentemente. Para 100 URLs sería muy lento. Solución: crear tareas con `asyncio.gather()`.

**Error 3:** No hay try/except para manejar timeouts, conexiones rechazadas, o errores HTTP (4xx, 5xx). Agregar `raise_for_status()` y manejar excepciones.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F (justificado) | 15 | /15 |
| 2. Multiple Choice | 25 | /25 |
| 3. Completar código | 35 | /35 |
| 4. Pregunta conceptual | 20 | /20 |
| 5. Debugging | 15 | /15 |
| **Total** | **100** | **/100** |

| Puntaje | Resultado |
|:-------:|:----------|
| 80-100 | ✅ Excelente — pasá al siguiente tema |
| 60-79 | 🟡 Bien — repasá los errores antes de seguir |
| 40-59 | 🔴 Regular — estudiá de nuevo y repetí la evaluación |
| < 40 | ❌ Repetí la semana de estudio y volvé a tomar la evaluación |

---

---

## 🇬🇧 English Section

Answer in English: What is an event loop? How does async/await differ from threading? Explain how asyncio.Semaphore works and why it's important for web scraping.
