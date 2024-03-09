# 🏋️ Ejercicio 08 — Playwright: Scraper SPA con Anti-detección

> **Nivel 2 | Semana 5**
> **Temas:** Playwright, network intercept, anti-detección JS, scraping inverso
> **Teoría relacionada:** `teoria/10-scraping-avanzado.md` (secciones 1-2)

---

## 🎯 Objetivo


📖 **In English:** Build a Playwright scraper for JavaScript-rendered pages. Handle dynamic content, click interactions, and implement stealth measures to avoid detection.

Escribir un scraper con Playwright que navegue una SPA, intercepte requests para bloquear recursos pesados, aplique anti-detección JS, y extraiga datos. Después, identificar la API oculta y replicarla con httpx.

## 📝 Consigna

### 1. Scraper con Playwright + Stealth

Creá `playwright_scraper.py` que:

- Lance Chromium headless con User-Agent realista (Windows Chrome 120+)
- Inyecte `add_init_script()` para ocultar `navigator.webdriver`
- Bloquee imágenes, fuentes, y CSS con `page.route()`
- Espere a que cargue el contenido dinámico con `wait_for_selector()`
- Extraiga datos de una tabla/lista usando locators
- Guarde cookies con `storage_state()` para reuso

```python
from playwright.async_api import async_playwright

class PlaywrightScraper:
    def __init__(self, headless: bool = True):
        ...

    async def scrape(self, url: str) -> list[dict]:
        """Navegar SPA y extraer datos."""
        ...

    async def close(self):
        """Cerrar browser."""
        ...
```

### 2. Scraping inverso (la API oculta)

Para el mismo sitio:

- Abrí F12 → Network → XHR/Fetch
- Identificá las llamadas a la API que devuelven JSON
- Replicá esas llamadas con `httpx`
- Compará: velocidad, peso de respuesta, robustez

```python
# api_scraper.py
class ApiScraper:
    async def scrape(self, url: str) -> list[dict]:
        """Llamar a la API oculta directamente."""
        ...
```

### 3. Métricas de comparación

Completá esta tabla para el sitio que elijas:

| Métrica | Playwright | httpx (API) |
|:--------|:----------:|:-----------:|
| Tiempo total (1 request) | | |
| Requests por minuto | | |
| MB descargados por request | | |
| Fiabilidad (1-10) | | |
| Líneas de código scraper | | |

### 4. Tests esperados

```python
# test_08_playwright.py

def test_anti_detection_oculta_webdriver(html_fixture):
    """Verificar que navigator.webdriver es undefined después de add_init_script."""
    ...

def test_network_intercept_bloquea_imagenes(mocker):
    """Verificar que page.route() aborta requests de tipo image."""
    ...

def test_api_scraper_vs_playwright_velocidad():
    """Comparar velocidad: Playwright vs httpx directo a API."""
    ...
```

## ✅ Criterios de aceptación

- [ ] El scraper navega una SPA y extrae datos sin hardcodear `time.sleep()`
- [ ] `add_init_script()` oculta efectivamente `navigator.webdriver`
- [ ] Las imágenes se bloquean en `page.route()` (verificable con logs)
- [ ] El scraper inverso (httpx a la API) es > 5x más rápido que Playwright
- [ ] Los tests verifican las propiedades de anti-detección

## 💡 Ayuda

- Probá con sitios que tengan datos en tablas/lista renderizadas con JS (ej: MercadoLibre resultados de búsqueda)
- Para detectar la API oculta: F12 → Network → XHR → recargar → buscar respuestas JSON
- `page.wait_for_selector("div.product-card", timeout=10000)` es mejor que `time.sleep(5)`
- Guardá cookies con `context.storage_state(path="cookies.json")`

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

