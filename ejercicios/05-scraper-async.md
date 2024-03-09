# 🏋️ Ejercicio 05 — Scraper Async con asyncio + Semaphore + Retry

> **Nivel 1 | Semana 1**
> **Temas:** asyncio, httpx, Semaphore, retry con backoff, logging estructurado
> **Teoría relacionada:** `teoria/09-python-avanzado.md` (sección 3), `teoria/04-observabilidad.md`

---

## 🎯 Objetivo


📖 **In English:** Convert a synchronous scraper to async using httpx and asyncio. Use semaphores to limit concurrent requests and handle errors with exponential backoff.

Escribir un scraper asíncrono que descargue N URLs en paralelo, limitando la concurrencia y reintentando con backoff exponencial cuando falle.

## 📝 Consigna

### 1. Cliente HTTP asíncrono con límite de concurrencia

Creá una clase `AsyncScraper` que:

- Reciba `max_concurrency: int = 10` y `max_retries: int = 3`
- Use `asyncio.Semaphore` para limitar requests simultáneas
- Use retry con backoff exponencial (1s, 2s, 4s) con jitter (±30%)
- Loguee cada request con structlog (inicio, éxito/error, duración)

```python
# Firma esperada
class AsyncScraper:
    def __init__(self, max_concurrency: int = 10, max_retries: int = 3):
        ...

    async def fetch(self, url: str) -> str:
        """Descargar una URL con semáforo + retry + backoff."""
        ...

    async def fetch_many(self, urls: list[str]) -> list[tuple[str, str | None]]:
        """Descargar todas las URLs en paralelo. Retorna [(url, html|None), ...]."""
        ...
```

### 2. Funcionalidades

- **Semáforo**: nunca más de `max_concurrency` requests activos
- **Retry**: hasta `max_retries` intentos, backoff exponencial con jitter
- **Logging**: cada request loguea url, intento, status, duración
- **Timeouts**: timeout de 10s por request, timeout total por URL de 30s
- **Manejo de errores**: 429 → retry, 5xx → retry, otros → falla inmediata
- **Métricas**: exponer un Counter de requests exitosos/fallidos (opcional, con prometheus_client)

### 3. Tests esperados

```python
# test_05_scraper_async.py

async def test_fetch_exitoso(mocker):
    """Mockear httpx y verificar que retorna el HTML."""
    ...

async def test_retry_en_429(mocker):
    """Simular 429 dos veces, 200 a la tercera. Verificar 3 intentos."""
    ...

async def test_semaphore_limita_concurrencia(mocker):
    """Verificar que no se supera max_concurrency en paralelo."""
    ...

async def test_timeout_lanza_excepcion(mocker):
    """Simular timeout y verificar que se lanza excepción después de retries."""
    ...
```

## ✅ Criterios de aceptación

- [ ] El scraper descarga 50 URLs en menos de 15s (con concurrencia=10)
- [ ] Con concurrencia=1, tarda ~10x más que con concurrencia=10
- [ ] Al recibir 429, reintenta al menos 2 veces antes de fallar
- [ ] Los logs son JSON estructurados con campos `event`, `url`, `attempt`, `duration_ms`
- [ ] Todos los tests pasan con pytest

## 💡 Ayuda

```python
import asyncio
import random
import structlog
from functools import wraps
from typing import Optional

logger = structlog.get_logger()

def async_retry(max_retries: int = 3, base_delay: float = 1.0):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(1, max_retries + 1):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries:
                        raise
                    delay = base_delay * (2 ** (attempt - 1)) * random.uniform(0.7, 1.3)
                    logger.warning("retry", attempt=attempt, delay=round(delay, 2), error=str(e))
                    await asyncio.sleep(delay)
        return wrapper
    return decorator
```

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

