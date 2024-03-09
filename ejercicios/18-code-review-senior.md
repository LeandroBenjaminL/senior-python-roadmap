# 🔍 Ejercicio 18 — Code Review como Senior

> **Nivel 2-3 | Semana 17**
> **Temas:** Code Review, Comunicación, Mentoring
> **Teoría relacionada:** `teoria/13-leadership-skills.md` (sección 1)

---

## 🎯 Objetivo


📖 **In English:** Review this scraper code as a Senior Engineer. Identify architecture, security, performance, and maintainability issues.

Practicar code review a nivel Senior: identificar problemas que un Junior/Mid no vería, y dar feedback constructivo.

## 📝 Consigna

### Parte 1: Revisá este PR (30 min)

```python
# scraper.py — PR #42: Agregar scraper de MercadoLibre

import requests
from database import Database

def scrape_mercadolibre():
    url = "https://api.mercadolibre.com/sites/MLA/search?q=celulares"
    response = requests.get(url)
    data = response.json()

    db = Database()
    for item in data["results"]:
        sql = f"INSERT INTO productos (id, titulo, precio, url) VALUES ('{item['id']}', '{item['title']}', {item['price']}, '{item['permalink']}')"
        db.execute(sql)

    return len(data["results"])
```

**Revisá el código como si fueras Senior.** Escribí tus comments considerando:

- 🟢 Funcionalidad: ¿qué pasa si la API devuelve error? ¿si no hay results?
- 🟡 Mantenibilidad: ¿nombres? ¿separación de responsabilidades?
- 🟠 Performance: ¿N+1 queries? ¿algo que debería ser async?
- 🔴 Seguridad: ¿SQL injection? ¿secrets?
- 🔵 Operaciones: ¿logging? ¿métricas? ¿healthchecks?

**Escribí tu review como comentario de PR.** Formatealo como:

```markdown
## Review — scraper.py PR #42

### 🔴 Bloqueante
- [L5] SQL injection: usás f-string para armar la query. Si item['title'] contiene
  una comilla, se rompe o peor. Usá parámetros con ? o %s.
- [L3] Sin manejo de errores: si la API responde 429, 500, o timeout, crashea.
  Agregá try/except + retry con backoff.

### 🟡 Recomendación
- [L1] El scraper es sincrónico. Para 10+ requests, esto va a ser muy lento.
  Considerá usar httpx async o aiohttp.
- [L8] Database() se crea por cada request. Usá pool de conexiones.

### 💬 Pregunta
- ¿Cómo probamos esto? ¿Mockeamos la API o hacemos test de integración?
```

### Parte 2: Revisá PRs reales (45 min)

Andá a GitHub y encontrá **3 PRs abiertos** en proyectos Python populares:

- [FastAPI](https://github.com/fastapi/fastapi/pulls)
- [Playwright Python](https://github.com/microsoft/playwright-python/pulls)
- [httpx](https://github.com/encode/httpx/pulls)
- O cualquier proyecto Python que uses

Para cada PR:

1. Leé el código cambiado
2. Escribí tu review (sin enviarla)
3. Comparala con los comments reales del PR
4. Anotá: ¿Qué se te escapó? ¿Qué viste que otros no vieron?

### Parte 3: Code Review Checklist personal

Armá tu propia checklist de code review en base a lo que aprendiste. Debería tener:

- 10-15 items (no más)
- Separada por categorías (Funcionalidad, Mantenibilidad, Performance, Seguridad, Operaciones)
- Cosas que un Junior/Mid normalmente no mira

Ejemplo:

```markdown
## My Code Review Checklist

### 🔴 Siempre
- [ ] SQL injection posible? (parametrized queries?)
- [ ] Error handling: ¿qué pasa si falla?
- [ ] Secrets hardcodeados?

### 🟡 Generalmente
- [ ] Performance: ¿N+1 queries? ¿algo cacheable?
- [ ] Tests: ¿cubren casos borde?
- [ ] Logging: ¿podemos debuggear en producción?
```

## ✅ Criterios de aceptación

- [ ] Review escrita para el PR de ejemplo (Parte 1)
- [ ] 3 PRs reales revisados y comparados (Parte 2)
- [ ] Checklist personal armada (Parte 3)
- [ ] Identificaste al menos 1 issue de seguridad
- [ ] Identificaste al menos 1 issue de performance
- [ ] Tus comments son constructivos, no críticas

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

