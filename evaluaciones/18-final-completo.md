# 📝 Final Completo — Senior Engineer

> **Temas:** TODOS (Python, SQL, Docker, K8s, Argo, System Design, Leadership, Operations, Algorithms, Behavioral)
> **Tiempo:** 90 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes. Simulá entrevista real.

---

## Instrucciones

- **90 minutos** exactos (simulá una entrevista de Senior real)
- **Sin ayuda externa** — no AI, no Google, no apuntes
- **Grabate** — en especial las partes de comunicación verbal
- Corregí con la clave al final

---

## 1. System Design (20 pts — 40 min recomendados)

**Problema:** Diseñá un **sistema de detección de cambios en sitios web competidores**.

### Contexto

Una empresa monitorea 500 sitios web de competidores. Cada vez que un competidor cambia el precio de un producto, la empresa quiere saberlo en menos de 1 hora. Los sitios son heterogéneos: algunos tienen API, otros son SPAs con JS, otros son HTML estático.

### Respondé

**1.1 (4 pts)** Requerimientos funcionales y no funcionales + estimación de escala (volumen, storage, QPS)

**1.2 (4 pts)** Arquitectura de alto nivel (diagrama ASCII o descripción detallada)

**1.3 (4 pts)** Deep dive: ¿cómo detectás cambios ESTRUCTURALES en el DOM? (no solo cambios de precio, sino que el sitio cambió su layout)

**1.4 (4 pts)** Deep dive: ¿cómo manejás los falsos positivos? (un contador de visitas que cambia cada vez no es un cambio real)

**1.5 (4 pts)** Trade-offs: ¿qué tecnologías elegiste, cuáles descartaste, y por qué?

---

## 2. Algoritmos (15 pts — 20 min)

**Problema:** Dado un array de strings, agrupá los anagramas.

```python
def group_anagrams(strs: list[str]) -> list[list[str]]:
    """
    Ej:
    Input: ["eat", "tea", "tan", "ate", "nat", "bat"]
    Output: [["eat","tea","ate"], ["tan","nat"], ["bat"]]
    """
    # Implementá
```

**Evaluación:**

- (5 pts) Solución correcta O(n *k log k) o O(n* k)
- (5 pts) Trade-offs (sort vs hash count)
- (5 pts) Edge cases + time/space complexity + comunicación en voz alta

---

## 3. Código (15 pts — 15 min)

**3.1 (8 pts)** Escribí una función async que implemente **retry con backoff exponencial y jitter** para un scraper. 3 intentos, backoff 1s, 2s, 4s, con jitter de ±20%.

**3.2 (7 pts)** Escribí un `Dockerfile` multi-stage y un `Deployment` de K8s mínimo para el scraper. Criterios: imagen < 200MB, no-root, healthcheck.

---

## 4. SQL (10 pts — 5 min)

**4.1 (5 pts)** Escribí una query que use `LAG()` para calcular la diferencia de precio entre el scrapeo actual y el anterior para cada producto.

```sql
-- Tabla: precios_historico (producto_id, precio, scraped_at)
-- Resultado esperado: producto_id, scraped_at, precio, diff_anterior
```

**4.2 (5 pts)** Escribí un MERGE que implemente SCD Type 2 para la tabla `precios_historico`.

---

## 5. Leadership + Operations (15 pts — 5 min)

**5.1 (5 pts)** Un stakeholder te dice: "El dashboard de scraping está caído desde ayer y nadie me avisó. ¿Por qué no hay reporting?" Respondé profesionalmente (situación real, no inventes excusas).

**5.2 (5 pts)** Definí un playbook de respuesta para un SEV2: scraper de MercadoLibre caído. Pasos concretos, tiempos, comunicación.

**5.3 (5 pts)** Describí 3 prácticas de seguridad que TODO scraper debería tener. Dá un ejemplo concreto de cada una.

---

## 6. Behavioral (15 pts — 5 min)

Elegí **UNA** de estas preguntas y respondé en formato STAR extendido (incluyendo alternativas consideradas y aprendizaje):

- **A:** "Contame de una vez que tuviste que tomar una decisión técnica difícil con información incompleta."
- **B:** "Contame de una vez que mejoraste la forma de trabajar del equipo."
- **C:** "Contame de una vez que recibiste críticas difíciles y cómo las manejaste."

---

## 7. Technical Writing (10 pts — 5 min)

Escribí un ADR breve para esta decisión:

**Decisión:** Usar **Playwright** en vez de **httpx** para scrapers de sitios SPA (React/Angular).

Incluí: contexto, 2+ opciones consideradas, decisión con criterios, consecuencias.

---

## 8. Clave de respuestas

### 1. System Design

**Arquitectura:**

- **Scheduler (CronJob K8s):** dispara el pipeline cada 30-60 min
- **Discovery Workers:** checkean sitemaps, RSS, o hacen HEAD request para detectar cambios
- **Scraper Workers (Playwright o httpx según el sitio):** scrapean solo si hubo cambio detectado
- **Differ:** compara el hash SHA256 del DOM actual vs anterior. Si cambia → extraer datos
- **Alert Engine:** si el precio cambió > X% o el DOM cambió estructuralmente → alertar
- **Storage:** SQL Server (histórico) + Redis (último hash por URL)

**Detección de cambios estructurales:**

- Guardar hash SHA256 del DOM completo después de normalizar (remover scripts, contadores dinámicos, timestamps)
- Si el hash cambia: extraer datos y comparar
- Si los datos extraídos son iguales a los anteriores → falso positivo (el cambio fue en una parte irrelevante)
- Si los datos cambiaron → cambio real

**Falsos positivos:**

- Ignorar cambios en nodos que contienen contadores de visita, timestamps, o IDs de sesión
- Usar selectores CSS específicos que ignoran ciertas secciones del DOM
- Comparación semántica (los datos extraídos) no estructural (el HTML crudo)

**Trade-offs:**

- Playwright para SPAs es más lento que httpx pero necesario para sitios con JS
- Cache de hashes en Redis consume memoria pero evita rescrapear sitios sin cambios
- Intervalo de 30 min: puede perderse cambios que duran menos tiempo

### 2. Algoritmos

```python
def group_anagrams(strs):
    groups = {}
    for s in strs:
        key = tuple(sorted(s))  # O(k log k) por string
        # Alternativa: key = tuple(Counter(s).items())  # O(k) pero más overhead
        groups.setdefault(key, []).append(s)
    return list(groups.values())
```

O(n *k log k) time, O(n* k) space. Trade-off: sorted es O(k log k) vs Counter O(k). Para strings cortos (< 100 chars), sorted es más simple y suficientemente rápido.

### 3. Código

**3.1 Retry con jitter:**

```python
async def fetch_with_retry(url: str, max_retries=3):
    for attempt in range(max_retries):
        try:
            async with httpx.AsyncClient(timeout=30) as c:
                r = await c.get(url)
                r.raise_for_status()
                return r.json()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            base_delay = 2 ** attempt  # 1, 2, 4
            jitter = base_delay * 0.2 * (random.random() * 2 - 1)  # ±20%
            await asyncio.sleep(base_delay + jitter)
```

**3.2 Dockerfile + Deployment:**

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.12-slim
RUN addgroup --system scraper && adduser --system --ingroup scraper scraper
USER scraper
WORKDIR /app
COPY --from=builder /root/.local /home/scraper/.local
COPY src/ ./src/
HEALTHCHECK CMD python -c "import httpx; httpx.get('http://localhost:8000/health')"
CMD ["python", "src/scraper.py"]
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scraper
spec:
  replicas: 3
  selector:
    matchLabels:
      app: scraper
  template:
    metadata:
      labels:
        app: scraper
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
      containers:
      - name: scraper
        image: scraper:1.0
        resources:
          limits: {memory: "256Mi", cpu: "500m"}
          requests: {memory: "128Mi", cpu: "250m"}
        livenessProbe:
          httpGet: {path: /health, port: 8000}
```

### 4. SQL

**4.1 LAG:**

```sql
SELECT producto_id, scraped_at, precio,
       LAG(precio) OVER (PARTITION BY producto_id ORDER BY scraped_at) AS precio_anterior,
       precio - LAG(precio) OVER (PARTITION BY producto_id ORDER BY scraped_at) AS diff
FROM precios_historico;
```

**4.2 SCD2 MERGE:** Ver evaluación 02 (clave completa de SCD2 MERGE).

### 5. Leadership + Operations

**5.1:** "Tenés razón, tendría que haber comunicado antes. Tuve estas opciones: (1) arreglarlo rápido sin avisar, (2) avisar apenas detecté el problema. Fallé en la opción 2 y es mi responsabilidad. Ya implementé: (a) alerta automática en Slack si el dashboard está caído, (b) reporte diario de estado a las 9 AM. No vuelve a pasar."

**5.2 Playbook SEV2:**

1. Detectar (0-5 min): alerta de rate de éxito < 90%
2. Triage (5-10 min): ¿solo ML o múltiples fuentes? ¿deploy reciente?
3. Mitigar (10-20 min): rollback si deploy reciente, bajar concurrencia si rate limit
4. Resolver (20-60 min): log del scraper, causa raíz, fix
5. Post-mortem (24h): timeline, 5 whys, acciones

**5.3 3 prácticas de seguridad:**

1. **No-root en containers** — USER scraper en Dockerfile, securityContext en K8s
2. **Validación de URLs** — whitelist de dominios, bloquear IPs privadas (anti-SSRF)
3. **Secrets management** — secrets en Vault/K8s, no en código ni env vars sin cifrar

### 6. Behavioral

(Respuesta modelo para opción A - el estudiante debe personalizar)
**S:** Necesitábamos elegir tecnología para el scraper. Sin benchmarks, sin experiencia previa del equipo en async.
**T:** Decidir: requests (seguro pero lento) o httpx async (rápido pero desconocido).
**A:** Evalué: requests es lo que el equipo conoce pero no escala para 2M URLs/día. httpx async tiene curva de aprendizaje pero escala. Decidí httpx con 1 semana de proof-of-concept + pair programming forzado las primeras 2 semanas.
**R:** En 1 mes, el equipo escribía código async cómodamente. Throughput 10x.
**L:** Invertir en capacitación del equipo al principio acelera la adopción. Si hubiera elegido requests por "seguridad", estaríamos stuck hoy.

### 7. ADR

```markdown
# ADR: Playwright para scrapers SPA

## Contexto
30% de los sitios a scrapear son SPAs (React/Angular/Vue).
httpx no ejecuta JS y obtiene páginas vacías en estos casos.

## Opciones
1. httpx + análisis de API (reversing F12): funciona pero cada SPA tiene APIs diferentes
2. Playwright (elegido): ejecuta JS, espera renders, interactúa con la página
3. Selenium: similar a Playwright pero más lento y menos mantenido

## Decisión
Playwright porque: es más rápido que Selenium, tiene mejor API Python,
espera inteligente de elementos, y soporta stealth anti-detección.

## Consecuencias
+ Scrapers funcionan en SPAs sin reversing manual
+ API consistente para todos los sitios
+ Soporte de stealth (navigator.webdriver, etc.)
- Más pesado que httpx (necesita Chromium)
- Mayor latencia por scrapeo
- Más consumo de recursos (CPU/RAM)
```

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje | Tiempo |
|:--------|:------:|:----------:|:------:|
| 1. System Design | 20 | /20 | (40 min) |
| 2. Algoritmos | 15 | /15 | (20 min) |
| 3. Código | 15 | /15 | (15 min) |
| 4. SQL | 10 | /10 | (5 min) |
| 5. Leadership + Ops | 15 | /15 | (5 min) |
| 6. Behavioral | 15 | /15 | (5 min) |
| 7. ADR | 10 | /10 | (5 min) |
| **Total** | **100** | **/100** | **(90 min)** |

| Puntaje | Resultado |
|:-------:|:----------|
| 85-100 | ✅ **SENIOR READY** — aplicá a todas las ofertas |
| 70-84 | 🟡 Casi listo — repasá las áreas débiles y repetí |
| 50-69 | 🔜 Necesitás más estudio (1-2 meses más) |
| < 50 | ❌ Volvé a estudiar los temas donde fallaste |

---

---

## 🇬🇧 English Section

Answer in English: Walk through your design for a distributed change detection system monitoring 500 competitor websites. Explain your architecture, how you handle false positives, and key trade-offs.
