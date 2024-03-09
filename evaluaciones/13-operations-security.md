# 📝 Evaluación 6 — Operations & Security

> **Temas:** Incident Response, SLOs, Error Budgets, OWASP, Secrets Management, SSRF
> **Semana:** 20
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** Un post-mortem "blameless" significa que nadie es responsable del incidente y no se toman acciones disciplinarias.
V / F — Justificación:

**1.2** SSRF (Server-Side Request Forgery) ocurre cuando un atacante logra que el servidor haga requests a recursos internos a los que no debería tener acceso.
V / F — Justificación:

**1.3** El Error Budget se calcula como `100% - SLO`. Si tenés SLO 99.9%, podés estar caído hasta 8 horas por mes sin violar el SLO.
V / F — Justificación:

**1.4** En un incidente SEV1, la prioridad #1 es encontrar la causa raíz antes de mitigar.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la primera acción que tomás cuando recibís una alerta de PagerDuty a las 3 AM?

- a) Llamar al TL para reportar el incidente
- b) Determinar SEV (severidad) y hacer triage
- c) Empezar a debuggear la causa raíz
- d) Escribir el post-mortem

**2.2** En OWASP, la vulnerabilidad más peligrosa para un scraper que acepta URLs arbitrarias es:

- a) SQL Injection
- b) SSRF (Server-Side Request Forgery)
- c) Cross-Site Scripting (XSS)
- d) Insecure Deserialization

**2.3** ¿Cómo se mitiga correctamente SSRF en un scraper?

- a) Usar HTTPS en vez de HTTP
- b) Validar que la URL resuelva a una IP pública (no 127.0.0.1, 10.x.x.x, 172.16.x.x, 192.168.x.x)
- c) Usar autenticación en todas las requests
- d) Rate-limiting todas las requests salientes

**2.4** Si tu equipo consumió el 90% del error budget en los primeros 15 días del mes, ¿qué acción es la más apropiada?

- a) Ignorarlo, el error budget se renueva el mes que viene
- b) Congelar deploys que no sean críticos y enfocar al equipo en estabilidad
- c) Aumentar el SLO para tener más error budget
- d) Hacer deploy de todas las features pendientes antes de que se acabe el budget

---

## 3. Simulación de Incidente (30 pts)

**Escenario:** Son las 2 AM. Te llega esta alerta:

```text
🔥 CRITICAL: scrape_success_rate < 80% (current: 45%)
   SLO: 99%
   Source: scraper-mercadolibre
   Started: 01:50 UTC
   Duration: ~10 min
```

Además, ves en Grafana que la cola de Kafka para ML tiene 50K mensajes sin procesar y creciendo.

Escribí tu respuesta completa para:

**3.1 (5 pts)** Triage: ¿Qué SEV asignás? ¿Qué más checkeás?
**3.2 (10 pts)** Mitigación: ¿Qué hacés primero? (Respuesta concreta, no genérica)
**3.3 (5 pts)** Resolución: ¿Cómo encontrás la causa raíz?
**3.4 (10 pts)** Post-mortem: Escribí el post-mortem completo (timeline, 5 whys, acciones)

---

## 4. Seguridad aplicada (20 pts)

**4.1 (10 pts)** Este scraper tiene un problema de seguridad grave. Identificalo y corregilo:

```python
@app.post("/api/scrape")
async def scrape_url(url: str):
    """Scrapea una URL. Peligro: acepta cualquier URL."""
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        return resp.json()
```

Escribí la versión segura con:

- Whitelist de dominios permitidos
- Validación de IP privada
- Timeout

**4.2 (5 pts)** ¿Por qué es peligroso tener la password de la base de datos en una variable de entorno sin cifrar? ¿Cuál es la alternativa correcta?

**4.3 (5 pts)** ¿Qué es Dependabot y por qué un Senior lo configura en todos sus proyectos?

---

## 5. SLOs (14 pts)

Definí SLOs y SLIs para un scraper distribuido que procesa 2M URLs/día.

**5.1 (4 pts)** Definí 3 SLIs (Service Level Indicators) y cómo los medís.
**5.2 (4 pts)** Definí 3 SLOs (Service Level Objectives) con valores concretos.
**5.3 (6 pts)** Explicá cómo usarías el Error Budget para decidir si hacer un deploy riesgoso. Dá un ejemplo numérico.

---

## 6. Clave de respuestas

### 1. V/F

**1.1** **Falso.** Blameless no significa "nadie es responsable". Significa que la cultura es de aprendizaje, no de culpa. Se busca la causa raíz del sistema, no de la persona. Si alguien cometió un error, se mejora el proceso para que sea más difícil cometerlo. Pero la persona sigue siendo responsable de arreglarlo.

**1.2** **Verdadero.** SSRF permite a un atacante hacer que el servidor fetchée recursos internos (127.0.0.1, 10.x.x.x, metadata de cloud providers). Crítico en scrapers que aceptan URLs arbitrarias.

**1.3** **Falso.** 0.1% de 30 días = 0.1% *30* 24 * 60 = ~43 minutos. No 8 horas.

**1.4** **Falso.** La prioridad #1 es **mitigar** (restaurar servicio). Rollback, feature flag off, escalar. La causa raíz se investiga después, cuando el servicio ya está funcionando.

### 2. Multiple Choice

**2.1: b.** Triage primero: ¿QUÉ tan grave? ¿Qué está afectado? Después mitigar, después debuggear.

**2.2: b.** SSRF es la más peligrosa para scrapers. Un atacante puede pasarle URLs como `http://localhost:1433` (SQL Server), `http://169.254.169.254` (metadata AWS), etc.

**2.3: b.** Validación de IP: whitelist de dominios + resolver IP + verificar que no sea privada.

**2.4: b.** Congelar deploys no críticos y enfocar en estabilidad. Es la respuesta del Senior: gestionar el error budget activamente.

### 3. Incidente (respuesta modelo)

**3.1 Triage:** SEV2 (un scraper caído, no todos). Checkear: deploy reciente? cambio de DOM? error en logs del scraper ML?

**3.2 Mitigación:** Rollback del último deploy del scraper ML. Si no hay deploy reciente: rate limiting de ML nos bloqueó → bajar concurrencia. Si cambió el DOM → activar scraper de respaldo con Playwright.

**3.3 Resolución:** Logs del scraper muestran HTTP 429 (rate limited). ML cambió su rate limiting. Solución: ajustar Semaphore de 10 a 5 para ML + agregar backoff más agresivo.

**3.4 Post-mortem:**

```markdown
# Post-Mortem: Scraper ML Rate Limited
Fecha: ... SEV: SEV2 Duración: 45 min Impacto: 50K URLs ML no procesadas
Causa raíz: ML cambió rate limit de 100 a 50 req/min sin aviso
Acciones:
1. [ ] Agregar rate limiting adaptativo por fuente (detectar 429, reducir concurrencia automáticamente)
2. [ ] Alerta temprana si rate de éxito de una fuente cae <90%
3. [ ] Documentar rate limits conocidos por fuente
```

### 4. Seguridad

**4.1 Versión segura:**

```python
ALLOWED_DOMAINS = ["mercadolibre.com.ar", "gob.ar", "example.com"]
BLOCKED_IPS = {"127.", "10.", "172.16.", "192.168.", "169.254.", "0."}

@app.post("/api/scrape")
async def scrape_url(url: str):
    parsed = urlparse(url)
    # 1. Validar whitelist de dominios
    if not any(parsed.hostname.endswith(d) for d in ALLOWED_DOMAINS):
        raise HTTPException(400, "Dominio no permitido")
    # 2. Resolver IP y validar
    ip = (await asyncio.to_thread(socket.gethostbyname, parsed.hostname))
    if any(ip.startswith(b) for b in BLOCKED_IPS):
        raise HTTPException(400, "IP interna bloqueada")
    # 3. Timeout
    async with httpx.AsyncClient(timeout=30) as client:
        resp = await client.get(url)
        return resp.json()
```

**4.2:** Variables de entorno sin cifrar pueden filtrarse (logs, dumps, procesos hijos, .env commiteado). Alternativa: Vault, AWS Secrets Manager, K8s Secrets montados como archivos con permisos 0400.

**4.3:** Dependabot escanea automáticamente las dependencias del repo y abre PRs cuando hay CVEs conocidas. Un Senior lo configura porque supply chain security es su responsabilidad, no de security.

### 5. SLOs

**5.1 SLIs:**

1. `scrape_success_rate`: % de URLs scrapeadas sin error (Prometheus counter)
2. `scrape_latency_p99`: latencia del scraping (Prometheus histogram)
3. `queue_depth`: cantidad de URLs encoladas sin procesar (Kafka lag)

**5.2 SLOs:**

1. 99% de URLs scrapeadas exitosamente
2. p99 de latencia < 5 segundos
3. Kafka lag < 10K mensajes en condiciones normales

**5.3 Error Budget:**
SLO 99% → Error Budget = 1% de URLs ≈ 20K URLs/día pueden fallar. Si en 10 días ya fallaron 18K URLs (90% del budget), congelo deploys riesgosos. El equipo se enfoca en estabilidad hasta fin de mes. Si después de estabilizar, el budget se recupera (menos fallas), puedo liberar deploys controlados.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Simulación incidente | 30 | /30 |
| 4. Seguridad | 20 | /20 |
| 5. SLOs | 14 | /14 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: Describe the incident response process. What is a blameless post-mortem and why is it important? Explain the principle of least privilege with an example.
