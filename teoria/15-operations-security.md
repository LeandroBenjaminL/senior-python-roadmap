# 🛡️ Operations & Security para Senior

> Un Senior no solo construye sistemas — los opera, los monitorea, y los asegura. Incident response, SLOs, OWASP, secrets management.
>
> **Peso en entrevista:** 🟡 Medio-Alto. Cada vez pesa más. Las empresas buscan seniors que entiendan que el código es solo el 30% del trabajo.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Incident Response | Cómo responder cuando todo se rompe |
| 2 | Post-mortems | Documentación blameless |
| 3 | SLOs, SLIs, SLAs | Métricas de confiabilidad |
| 4 | Error Budgets | Cuánto podés fallar |
| 5 | OWASP Top 10 | Seguridad para APIs y scrapers |
| 6 | Secrets Management | Cómo manejar credenciales |
| 7 | Supply Chain Security | Dependencias, SBOM, Dependabot |
| 8 | Principio de Mínimo Privilegio | Containers, service accounts, RBAC |
| 9 | Disaster Recovery | Cómo recuperarse de un desastre |
| 10 | En la entrevista | Lo que suma puntos |

---

## 1. 🚨 Incident Response

📖 **In English:** Incident response follows a structured process: detect (monitoring alerts), triage (assess severity), mitigate (stop the bleeding), resolve (fix root cause), and learn (post-mortem with action items).


### 1.1 Severity Levels

| SEV | Definición | Ejemplo | Tiempo de respuesta |
|:---:|:-----------|:--------|:-------------------:|
| **SEV1** | Caída total del sistema | Todos los scrapers caídos, datos no se actualizan | < 15 min |
| **SEV2** | Funcionalidad crítica afectada | Un scraper principal caído, 30% de datos perdidos | < 1 h |
| **SEV3** | Funcionalidad menor afectada | Dashboard lento, scraper de fuente secundaria caído | < 1 día |
| **SEV4** | Cosméticos o no urgentes | Error en log que no afecta nada, typo en doc | Siguiente sprint |

### 1.2 El playbook de respuesta

```text
FASE 1 — DETECTAR (0-5 min)
  1. ¿Llegó alerta? → Checkear PagerDuty / Slack / Grafana
  2. ¿Alguien reportó? → Checkear #incidents channel
  3. ¿Dashboard muestra anomalía? → Checkear Prometheus + Grafana

FASE 2 — TRIAGE (5-15 min)
  1. ¿Qué tan grave? → Determinar SEV
  2. ¿Qué está afectado? → Service, usuarios, datos
  3. ¿Cuándo empezó? → Timeline en Grafana
  4. ¿Hay rollback posible? → Último deploy? Feature flag?

FASE 3 — MITIGACIÓN (15-60 min)
  Objetivo: RESTAURAR SERVICIO, no encontrar causa raíz
  1. Rollback del último deploy si aplica
  2. Feature flag off si aplica
  3. Escalar a más personas si es SEV1
  4. Comunicar: #incidents channel + stakeholders

FASE 4 — RESOLUCIÓN (1-4 h)
  1. Encontrar causa raíz
  2. Implementar fix permanente
  3. Monitorear que el fix funciona
  4. Escribir post-mortem

FASE 5 — POST-MORTEM (24-48 h después)
  1. Timeline detallado
  2. Impacto (usuarios afectados, datos perdidos, tiempo de caída)
  3. Causa raíz (5 Whys)
  4. Acciones correctivas (con dueños y deadlines)
  5. Blameless (sin culpa)
```

### 1.3 Ejemplo de respuesta para scraper

> **"Son las 3 AM y el scraper se está cayendo. Todos los datos de producción están detenidos."**

**Respuesta Senior:**

```text
1. Detecto: Alerta de Grafana → SCRAPE_SUCCESS_RATE < 90%
2. Triage: ¿Solo un scraper o todos? ¿Último deploy cuándo?
   → Solo el scraper de MercadoLibre falla. Último deploy: hace 2 horas.
3. Mitigo: Rollback del deploy del scraper de ML.
   Mientras tanto, los otros scrapers siguen funcionando.
   Tiempo: 5 min.
4. Investigo: El nuevo parser no manejaba un cambio en el DOM de ML.
   Fix: Agregar validación estructural + alerta si el DOM cambia.
5. Post-mortem: Documento timeline, causa raíz, acciones.
   Agrego: healthchecks de estructura de DOM + rollback automático.
```

---

## 2. 📋 Post-mortems

📖 **In English:** Post-mortems are blameless analyses of incidents. Focus on what went wrong, why detection failed, how response could improve, and systemic fixes. The goal is learning, not blame.


### Template

```markdown
# Post-Mortem: Scraper ML caído

**Fecha:** 2026-07-08
**Duración:** 2 horas (03:00 - 05:00 UTC)
**SEV:** SEV2
**Impacto:** 150K URLs de MercadoLibre no procesadas

## Timeline
| Hora | Evento |
|:-----|:-------|
| 03:00 | Alerta: SCRAPE_SUCCESS_RATE < 90% |
| 03:02 | Triage: solo scraper ML fallando, otros OK |
| 03:05 | Rollback del deploy de ML |
| 03:07 | Scraper ML recuperado, cola procesándose |
| 04:00 | Cola recuperada, sistema normal |
| 05:00 | Post-mortem iniciado |

## Causa Raíz (5 Whys)
1. El scraper ML falló → ¿Por qué? → El parser no manejaba el nuevo DOM
2. ¿Por qué no manejaba el nuevo DOM? → El DOM cambió sin aviso
3. ¿Por qué no detectamos el cambio? → No había validación estructural
4. ¿Por qué no había validación? → No era prioridad en el sprint
5. ¿Por qué no era prioridad? → No había SLO de tasa de éxito por fuente

## Acciones
| Acción | Dueño | Deadline |
|:-------|:------|:--------:|
| Agregar healthcheck de estructura de DOM (SHA256) | vos | 2026-07-10 |
| Agregar alerta si SHA256 cambia | vos | 2026-07-10 |
| Implementar rollback automático en CI/CD | infra | 2026-07-15 |
| Definir SLO de tasa de éxito por fuente | equipo | 2026-07-12 |

## Blameless
Este incidente no fue culpa de la persona que deployó.
Fue un gap de proceso: no teníamos detección de cambios de DOM ni rollback automático.
Las acciones correctivas están diseñadas para cerrar ese gap.
```

---

## 3. 📊 SLOs, SLIs, SLAs

📖 **In English:** SLI (Service Level Indicator) — measured metric. SLO (Service Level Objective) — target value. SLA (Service Level Agreement) — contractual commitment. Example: 99.9% uptime SLO for a scraping service.


### Definiciones

```text
SLI (Service Level Indicator) → QUÉ medís
  - Latencia (p50, p95, p99)
  - Tasa de error (% de requests que fallan)
  - Throughput (URLs procesadas/segundo)
  - Disponibilidad (% de uptime)

SLO (Service Level Objective) → QUÉ prometés INTERNAMENTE
  - 99.9% de requests con latencia < 500ms
  - 99% de URLs procesadas exitosamente
  - 99.99% uptime del API

SLA (Service Level Agreement) → QUÉ prometés AL CLIENTE
  - 99.9% uptime mensual (con compensación si no se cumple)
  - Generalmente más flexible que SLO (SLO es más estricto)
```

### SLOs para scraper

```python
# Ejemplo de SLOs para un scraper distribuido
SLOS = {
    "scrape_success_rate": {
        "description": "Porcentaje de URLs scrapeadas exitosamente",
        "slo": 99.0,  # 99% de URLs deben ser scrapeadas OK
        "slis": {
            "scrape_total": "prometheus counter",
            "scrape_failed": "prometheus counter",
        }
    },
    "scrape_latency_p99": {
        "description": "Latencia del scraping (p99)",
        "slo": 5.0,  # 5 segundos
        "slis": {
            "scrape_duration_seconds": "prometheus histogram",
        }
    },
    "api_uptime": {
        "description": "Disponibilidad de la API FastAPI",
        "slo": 99.99,  # ~4.3 min de downtime por mes
        "slis": {
            "api_requests_total": "prometheus counter",
            "api_errors_total": "prometheus counter",
        }
    }
}
```

### Lo que un Senior SABE

> No definas SLOs en el vacío. Basalos en:
>
> 1. **Necesidades del negocio** — ¿Cada cuánto necesitan los datos actualizados?
> 2. **Datos históricos** — ¿Cuál es la tasa de éxito real?
> 3. **Capacidad del equipo** — ¿Podés mantener este SLO sin quemarte?

---

## 4. 💰 Error Budgets

📖 **In English:** Error budget = 100% - SLO. It's the acceptable amount of unreliability. Use it to decide when to ship risky changes vs focus on stability. Running out of budget means stop shipping.


### El concepto

```text
Error Budget = 100% - SLO

Si SLO = 99.9%:
  Error Budget = 0.1% del tiempo
    0.1% de 30 días = ~43 minutos de downtime por MES

Si tenés SLO 99.9%, podés estar caído 43 min/mes SIN violar el SLO.

El error budget es como un presupuesto de fallas.
Podés "gastarlo" en:
- Deploys arriesgados
- Experimentos
- Refactors grandes

Si se ACABA el error budget:
- 🛑 PARÁ los deploys hasta el próximo mes
- 🔧 Enfocate en estabilidad
- 📊 Revisá qué está causando tanto downtime
```

### Pregunta de entrevista

> **"Tu equipo tiene SLO 99.9%. Consumieron el 80% del error budget en los primeros 10 días del mes. ¿Qué hacés?"**

**Respuesta Senior:**
"1. **Congelo deploys riesgosos** — solo hotfixes críticos.
2. **Analizo causas** — ¿son deploys fallando? ¿infra inestable? ¿picos de tráfico?
3. **Priorizo estabilidad** — el equipo se enfoca en reducir incidents lo que resta del mes.
4. **Comunico al equipo** — 'gastamos 80% del error budget en 10 días. Próximos 20 días: solo estabilidad. Revisamos procesos en la retro.'
5. **Propongo cambios** — si son deploys fallando: más tests, canary releases, feature flags. Si es infra: revisar autoscaling, capacity planning."

---

## 5. 🔒 OWASP Top 10

📖 **In English:** The OWASP Top 10 lists critical web security risks. For scrapers: injection (SQL injection via parameters), broken authentication (leaked API keys), and security misconfiguration (exposed endpoints).


### Versión Senior (aplicada a scraping/APIs)

| # | Vulnerabilidad | Cómo aplica | Mitigación Senior |
|:-:|:---------------|:------------|:------------------|
| **1** | **Broken Access Control** | Endpoints del scraper sin auth | Auth en toda API. Scope limits: scraper A no puede acceder a datos de scraper B. |
| **2** | **Cryptographic Failures** | Secrets en env vars sin cifrar | Vault / K8s Secrets / AWS Secrets Manager. Nunca secrets en código. |
| **3** | **Injection** | SQL injection en queries del scraper | Siempre parametrized queries. Nunca f-strings en SQL. Validar inputs. |
| **4** | **Insecure Design** | Scraper no valida estructura, mete basura | Rate limiting, validación estructural, quota por usuario. |
| **5** | **Security Misconfiguration** | Docker como root, K8s permisos default | USER no-root, read-only rootfs, security context en K8s. |
| **6** | **Vulnerable Components** | Dependencies con CVEs | Dependabot, `pip audit`, `safety review`, SBOM. |
| **7** | **Auth Failures** | JWT sin refresh | JWT corto (15 min) + refresh token. MFA si es crítico. |
| **8** | **Data Integrity Failures** | No validar firmas de datos scrapeados | SHA256 de estructura, checksums, firmas. |
| **9** | **Logging Failures** | No loguear intentos maliciosos | Logging estructurado de auth failures, rate limit hits. |
| **10** | **SSRF** | Scraper acepta URLs arbitrarias y las fetcha desde adentro de la red | Whitelist de dominios. No permitir IPs internas (127.0.0.1, 10.x.x.x). |

### SSRF: la vulnerabilidad más peligrosa para scrapers

Lo que un Senior sabe:

```python
# ❌ MAL — cualquier URL que le pases, la fetchea
async def scrape_url(url: str):
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)  # SSRF: puede fetchar http://localhost:1433
        return resp.text

# ✅ BIEN — validar que la URL es externa
import urllib.parse

ALLOWED_DOMAINS = {"example.com", "gob.ar", "mercadolibre.com.ar"}
BLOCKED_IPS = {"127.0.0.1", "10.", "172.16.", "192.168.", "169.254."}

async def scrape_url_safe(url: str):
    parsed = urllib.parse.urlparse(url)

    # 1. Validar dominio
    domain = parsed.hostname
    if not any(domain.endswith(allowed) for allowed in ALLOWED_DOMAINS):
        raise ValueError(f"Dominio no permitido: {domain}")

    # 2. Resolver IP y validar que no sea interna
    import socket
    ip = socket.gethostbyname(domain)
    if any(ip.startswith(blocked) for blocked in BLOCKED_IPS):
        raise ValueError(f"IP interna bloqueada: {ip}")

    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        return resp.text
```

---

## 6. 🔑 Secrets Management

📖 **In English:** Never hardcode secrets. Use environment variables, Vault, or Kubernetes Secrets. Rotate keys regularly. Scan for secrets in Git with tools like git-secrets or truffleHog.


### Lo que un Junior NO sabe

```python
# ❌ MAL: secrets en código
DB_PASSWORD = "SuperSecret123!"
API_KEY = "sk-abc123..."
```

```python
# ❌ MAL: secrets en env vars sin protección
import os
DB_PASSWORD = os.getenv("DB_PASSWORD")  # Mejor, pero sin cifrar en el env file
```

### Lo que un Senior SABE

```text
Los secrets:

1. NO van en código (ni en comments, ni en docs, ni en git history)
2. NO van en env vars sin cifrar (el archivo .env se puede filtrar)
3. Van en un vault: HashiCorp Vault, AWS Secrets Manager, K8s Secrets
4. Se rotan periódicamente (cada 90 días)
5. Tienen auditoría (quién accedió, cuándo)
6. Tienen mínimo privilegio (cada servicio tiene solo los secrets que necesita)
```

### Best practices

```yaml
# K8s: Secrets como mounted files, no env vars
apiVersion: v1
kind: Secret
metadata:
  name: scraper-secrets
type: Opaque
data:
  db_password: <base64>  # K8s encripta en etcd
---
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: scraper
    volumeMounts:
    - name: secrets
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secrets
    secret:
      secretName: scraper-secrets
```

---

## 7. 📦 Supply Chain Security

📖 **In English:** Supply chain security: verify dependency integrity with checksums, use trusted registries, scan for vulnerabilities with Snyk or Dependabot, and pin dependency versions for reproducibility.


En 2024, ataques a supply chain (dependencias maliciosas) crecieron 400%. Un Senior sabe proteger su pipeline.

### Lo mínimo

| Práctica | Herramienta | Cómo |
|:---------|:------------|:-----|
| **Scan dependencies for CVEs** | `pip audit`, `safety`, Dependabot, Snyk | CI/CD check: si hay CVE crítica, el build falla |
| **Pin versions** | `pip freeze` con hashes | `requirements.txt` con versiones exactas + hash verificados |
| **SBOM (Software Bill of Materials)** | `pip-licenses`, CycloneDX | Generar SBOM en cada build |
| **Dependency review** | GitHub Dependency Review | Bloquear PRs que agregan dependencias con CVEs |
| **Minimal base images** | Distroless, alpine | Menos dependencias = menos superficie de ataque |

---

## 8. 🚪 Principio de Mínimo Privilegio

📖 **In English:** Grant the minimum permissions needed for a task. Use dedicated ServiceAccounts per scraper, restrict database access to specific tables, and use network policies to limit pod communication.


### Containers

```dockerfile
# ❌ MAL: root user
FROM python:3.12-slim
RUN pip install ...
CMD ["python", "scraper.py"]
```

```dockerfile
# ✅ BIEN: no-root user
FROM python:3.12-slim
RUN addgroup --system scraper && adduser --system --ingroup scraper scraper
USER scraper
WORKDIR /app
COPY --chown=scraper:scraper . .
RUN pip install --user ...
CMD ["python", "scraper.py"]
```

### K8s

```yaml
# Security Context en K8s
securityContext:
  runAsNonRoot: true
  runAsUser: 1001
  runAsGroup: 1001
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]  # Sin capabilities extra
    add: ["NET_BIND_SERVICE"]  # Solo lo mínimo necesario
  allowPrivilegeEscalation: false
  seccompProfile:
    type: RuntimeDefault
```

### RBAC

```yaml
# ❌ MAL: cluster-admin para todo
kind: ClusterRoleBinding
subjects:
- kind: ServiceAccount
  name: scraper
roleRef:
  kind: ClusterRole
  name: cluster-admin  # TODO el cluster!

# ✅ BIEN: solo lo que necesita
kind: Role
metadata:
  namespace: scrapers
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "create", "update"]
```

---

## 9. 🌀 Disaster Recovery

📖 **In English:** Disaster Recovery plans restore service after catastrophic failure. Key metrics: RTO (Recovery Time Objective — how fast to restore) and RPO (Recovery Point Objective — how much data loss is acceptable).


### Estrategias

| Estrategia | RPO (pérdida de datos) | RTO (tiempo de recuperación) | Costo |
|:-----------|:----------------------:|:----------------------------:|:-----:|
| **Backup diario** | 24 h | 4-8 h | Bajo |
| **Backup + WAL logs** | 1 h | 1-2 h | Medio |
| **Multi-AZ / Always On** | ~0 (síncrono) | < 1 min | Alto |
| **Multi-región activo** | ~0 | < 1 min | Muy alto |

### Lo que un Senior pregunta

> **Antes de diseñar DR, preguntá:**
>
> - ¿Cuántos datos podemos perder? (RPO)
> - ¿Cuánto tiempo podemos estar caídos? (RTO)
> - ¿Cuánto cuesta estar caído? ($$$/hora de downtime)
> - ¿Qué prioridad tiene esto vs otros proyectos?

---

## 10. 🎯 En la entrevista

### Preguntas típicas

| Pregunta | Lo que evalúa |
|:---------|:--------------|
| "Se cayó en producción a las 3 AM. ¿Qué hacés?" | Incident response process |
| "¿Cómo definís SLOs para un sistema?" | Conocimiento de SRE concepts |
| "¿Qué es SSRF y cómo prevenirlo?" | Security awareness |
| "¿Cómo manejás secrets?" | Security maturity |
| "¿Cómo protegés tu pipeline de dependencias maliciosas?" | Supply chain security |
| "¿Tu scraper acepta URLs arbitrarias? ¿Qué puede salir mal?" | SSRF awareness |

---

*Teoría complementaria al plan Senior. La seguridad y operaciones son responsabilidad de TODO Senior, no solo de infra o security.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| incident | incidente | production incident |
| response | respuesta | incident response process |
| post-mortem | análisis posterior | post-mortem analysis |
| authentication | autenticación | user authentication |
| authorization | autorización | access authorization |
| secrets | secretos | secrets management (Vault) |
| vulnerability | vulnerabilidad | security vulnerability (CVE) |
| mitigation | mitigación | risk mitigation strategy |
