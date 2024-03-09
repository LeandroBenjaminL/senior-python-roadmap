# 🔒 Evaluación: Seguridad en Arquitectura y Operaciones

> **Tipo:** Security Review
> **Duración estimada:** 35-45 minutos
> **Evalúa:** Capacidad de identificar vulnerabilidades en diseño/arquitectura, no solo en código
> **Modalidad:** 3 escenarios de seguridad con análisis de amenazas y mitigación

---

## 📋 Instrucciones

Para cada escenario:

1. **Identificá las vulnerabilidades** (no solo las obvias — pensá en profundidad)
2. **Clasificalas por impacto** (crítico, alto, medio, bajo)
3. **Proponé mitigaciones** con trade-offs (no todo se puede arreglar)
4. **Pensá como atacante** — ¿cómo explotarías este sistema?

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Cobertura de amenazas | 25% | Encuentra vulnerabilidades en múltiples capas (red, app, datos, infra) |
| Clasificación por impacto | 20% | Prioriza bien — no trata todo como crítico ni todo como bajo |
| Mitigaciones realistas | 25% | Propone soluciones viables, no "arreglar todo YA" |
| Pensamiento ofensivo | 15% | Muestra cómo explotaría la vulnerabilidad (no solo que existe) |
| Trade-offs | 15% | Reconoce que seguridad siempre compite con velocidad/costo |

---

## 📝 Escenario 1: La API del scraper sin protección

### Contexto

Tu scraper expone una API FastAPI pública para que los clientes consulten datos scrapeados. La API tiene 3 endpoints:

```python
@app.get("/api/v1/datos")
def get_datos(fuente: str, fecha_desde: str, fecha_hasta: str, limit: int = 100):
    query = f"""
        SELECT * FROM ScrapedData
        WHERE fuente = '{fuente}'
        AND fecha BETWEEN '{fecha_desde}' AND '{fecha_hasta}'
        ORDER BY fecha DESC
        LIMIT {limit}
    """
    return ejecutar_query(query)

@app.get("/api/v1/fuentes")
def get_fuentes():
    return listar_fuentes()

@app.post("/api/v1/admin/reprocesar")
def reprocesar_fuente(fuente_id: int):
    # Reprocesa los últimos 30 días de una fuente
    scheduler.agregar_job(fuente_id, reprocesar=True)
    return {"status": "ok"}

# Atención: no hay auth, no hay rate limiting, no hay validación
```

### Tu tarea

1. Identificá todas las vulnerabilidades (hay 5+)
2. Clasificalas por severidad
3. Proponé mitigaciones

<details>
<summary>🔍 Resolución posible</summary>

### Vulnerabilidades identificadas

| # | Vulnerabilidad | Severidad | Tipo |
| :-- | :--------------- | :---------: | :----- |
| 1 | **SQL Injection** en `fuente`, `fecha_desde`, `fecha_hasta` | 🔴 Crítico | Data breach |
| 2 | **Sin autenticación** en endpoint admin `/reprocesar` | 🔴 Crítico | Acceso no autorizado |
| 3 | **Sin rate limiting** — ataque de fuerza bruta/scraping masivo | 🟡 Alto | Abuso de recursos |
| 4 | **Sin validación de tipos** — `limit` sin cota superior | 🟡 Medio | DoS parcial |
| 5 | **SQL Injection** también en query builder (concatenación directa) | 🔴 Crítico | Data breach |
| 6 | **Exposición de estructura interna** — los nombres de columna se filtran en errores si la query falla | 🟡 Medio | Information disclosure |
| 7 | **Logging sin sanitización** — si alguien inyecta en `fuente`, los logs capturan payloads maliciosos | 🟢 Bajo | Log poisoning |

### Cómo lo explotaría un atacante

```bash
# 1. SQL Injection para listar tablas
curl "https://api.scraper.com/api/v1/datos?fuente=' UNION SELECT name FROM sys.tables--"

# 2. Reprocesar sin auth (DoS + costo)
curl -X POST "https://api.scraper.com/api/v1/admin/reprocesar?fuente_id=1"

# 3. Exfiltrar datos masivamente
curl "https://api.scraper.com/api/v1/datos?limit=1000000&fuente=..."
```

### Mitigaciones

| Prioridad | Fix | Dificultad |
| :---------- | :---- | :----------- |
| 🔴 **Crítico** | Parametrizar queries (SQLAlchemy/parameterized queries), NO concatenar strings | 1 hora |
| 🔴 **Crítico** | Agregar API key + autenticación en endpoints admin | 2 horas |
| 🟡 **Alto** | Rate limiting con Redis (100 req/min por IP) | 1 hora |
| 🟡 **Medio** | Validar y acotar `limit` (max 1000), validar fechas | 30 min |
| 🟢 **Bajo** | Sanitizar inputs en logs, no exponer stack traces en producción | 30 min |

**Trade-off:** Rate limiting agrega latencia (checkear Redis por request). Alternativa: rate limiting a nivel de gateway (Nginx/API Gateway) es más performante pero requiere configurar la capa de infraestructura.
</details>

---

## 📝 Escenario 2: Secrets en el scraper

### Contexto

El scraper necesita credenciales para acceder a fuentes privadas (APIs con auth), además de credenciales de DB y cloud. El equipo deploya con Kubernetes. Actualmente, las credenciales están en:

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scraper-config
data:
  DB_PASSWORD: "S3nh4F4c1l123!"
  AWS_SECRET_KEY: "wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY"
  API_KEY_GOBIERNO: "abc123def456"
  PROXY_PASSWORD: "proxy123"
```

```python
# scraper/config.py
DB_PASSWORD = os.getenv("DB_PASSWORD")
AWS_SECRET_KEY = os.getenv("AWS_SECRET_KEY")
```

```dockerfile
# Dockerfile
ENV DB_PASSWORD="S3nh4F4c1l123!"
```

### Tu tarea

1. Identificá los problemas de seguridad de este setup
2. Proponé una solución completa usando K8s secrets + external secrets manager
3. ¿Cómo manejás la rotación de credenciales?

<details>
<summary>🔍 Resolución posible</summary>

### Problemas

| # | Problema | Riesgo |
| :-- | :--------- | :------- |
| 1 | ConfigMap NO está cifrado — cualquiera con acceso al cluster ve las creds | Alto |
| 2 | Passwords en Dockerfile (layer de imagen) — cualquiera con acceso a la imagen ve las creds | Alto |
| 3 | Passwords hardcodeadas en YAML — en git → cualquiera con acceso al repo ve las creds | Alto |
| 4 | Sin rotación de credenciales — si se filtran, valen para siempre | Alto |
| 5 | Passwords débiles — "S3nh4F4c1l123!" se crackea en segundos | Alto |

### Solución

```yaml
# 1. K8s Secrets (cifrados en etcd, no en ConfigMap)
apiVersion: v1
kind: Secret
metadata:
  name: scraper-secrets
type: Opaque
data:
  # Base64 — mejor que texto plano, pero sigue siendo débil
  # Usar External Secrets Operator para el mundo real
  DB_PASSWORD: UzNuaDRGNGMxbDEyMyE=
---
# 2. External Secrets Operator + AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: scraper-external-secret
spec:
  refreshInterval: "1h"  # rota cada hora
  secretStoreRef:
    name: aws-secrets
    kind: SecretStore
  target:
    name: scraper-secrets
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: /scraper/prod/db-password
    - secretKey: AWS_SECRET_KEY
      remoteRef:
        key: /scraper/prod/aws-key
---
# 3. En el Deployment, montar como env vars desde Secrets
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: scraper
        envFrom:
          - secretRef:
              name: scraper-secrets
        # O mejor: montar como archivos para evitar env vars en `/proc`
        # volumeMounts:
        #   - name: secrets
        #     mountPath: "/etc/secrets"
        #     readOnly: true
```

**Rotación de credenciales:**

- **Automática:** External Secrets Operator refresca cada hora. AWS Secrets Manager rota automáticamente.
- **App side:** no cachear credenciales en memoria. Leer de `/etc/secrets` en cada request si es posible, o al menos validar periodicamente.
- **Incidente:** si una credencial se filtra, revocarla en AWS Secrets Manager → el operador detecta el cambio → el pod se actualiza en ~1 hora.

**Trade-off:** External Secrets Operator agrega complejidad al cluster (un CRD, un controller). Para un equipo chico, K8s Secrets con cifrado en etcd + buena rotación manual puede ser suficiente.

**Lo más crítico:** sacar las credenciales de Git. Eso es lo que realmente duele cuando se filtra.
</details>

---

## 📝 Escenario 3: Dependencias sin control

### Contexto

Tu scraper de Python usa estas dependencias:

```txt
# requirements.txt
requests==2.28.1
beautifulsoup4==4.11.1
psycopg2==2.9.5
pyyaml==5.4         # versión vieja, CVE conocida
lxml==4.8.0          # versión vieja, CVE conocida
cryptography==3.4.8  # versión con CVE-2024-0727
pandas==1.3.5        # 2 versiones atrás
playwright==1.30.0   # versión vieja
```

También hay dependencias transitivas que no están listadas pero se instalan igual (`urllib3`, `certifi`, `jsonschema`).

### Tu tarea

1. ¿Cuáles son los riesgos de este setup?
2. ¿Cómo armás un proceso de gestión de dependencias para un equipo de 6 personas?
3. Proponé un pipeline de CI/CD que prevenga dependencias vulnerables

<details>
<summary>🔍 Resolución posible</summary>

### 1. Riesgos

| Riesgo | Impacto |
| :------- | :-------- |
| **CVE conocidas en producción** — pyyaml 5.4 ejecuta código arbitrario con `yaml.load()` sin SafeLoader | Crítico |
| **Vulnerabilidades en transitivas** — no sabemos qué versión de `urllib3` se instaló | Alto |
| **Versiones fijas (pin)** — no reciben patches de seguridad automáticos | Medio |
| **Dependencias abandonadas** — si una lib no se actualiza, las CVEs no se arreglan | Medio |
| **Diff demasiado grande en versiones** — actualizar todo de golpe es riesgoso | Medio |

### 2. Proceso de gestión

```
1. Dependencias en dos tiers:
   - Core: requests, playwright, psycopg2 → pin exacto + PR para actualizar
   - Transitives: no pin, tests + lockfile (pip freeze)

2. Lockfile + hash:
   - pip freeze > requirements-lock.txt (con hashes)
   - Verificar integridad en CI: pip install --require-hashes

3. Escaneo automático:
   - Semanal: pip-audit + GitHub Dependabot
   - En cada PR: si agrega una dep con CVE, bloquea el merge

4. Política de actualización:
   - Patch (1.2.3 → 1.2.4): automática si tests pasan
   - Minor (1.2 → 1.3): PR automático, revisión humana
   - Major (1 → 2): revisión humana + pruebas manuales

5. Deprecation budget:
   - Max 2 dependencias con CVEs conocidas en producción
   - Si se supera, el pipeline falla
```

### 3. Pipeline CI/CD

```yaml
# .github/workflows/dependency-check.yml
name: Dependency Security
on:
  schedule:
    - cron: '0 6 * * 1'  # lunes 6am
  pull_request:
    paths:
      - 'requirements*.txt'

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install pip-audit pip-licenses

      - name: Audit CVEs
        run: |
          pip-audit --require-hashes -r requirements-lock.txt
          # Falla si hay CVEs HIGH o CRITICAL

      - name: Check license compliance
        run: |
          pip-licenses --allow-only="MIT;Apache-2.0;BSD-3-Clause;BSD-2-Clause;Python-2.0"

      - name: Check abandoned dependencies
        run: |
          # Usar pip-check o librería custom
          python scripts/check_deprecated.py requirements.txt
```

**Trade-off:** Un proceso de seguridad de dependencias bien aceitado requiere mantenimiento. Dependabot puede generar 10 PRs/semana. El equipo necesita acordar cuándo decir "esto no es crítico, lo dejamos para el próximo sprint".

**Lo que ningún Senior hace:** ignorar las dependencias hasta que explotan. Las CVEs en pyyaml/lxml/cryptography son conocidas desde hace años.
</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Señales |
| :------ | :-------- |
| 🟢 **Senior** | Encuentra vulnerabilidades en todas las capas. Prioriza por impacto. Propone mitigaciones realistas con trade-offs. Muestra pensamiento ofensivo ("cómo explotaría esto"). |
| 🟡 **Mid** | Encuentra las vulnerabilidades obvias (SQLi, auth faltante) pero no las sutiles (logging, transitivas, estructura). Propone fixes sin considerar costo. |
| 🔴 **Junior** | Solo encuentra SQL Injection. Propone "arreglar todo YA" sin priorizar. No considera trade-offs seguridad vs velocidad. |

---

*Complementa la teoría de Operations & Security (15-operations-security.md) y API Design (23-api-design-philosophy.md). Para profundizar: OWASP Top 10, STRIDE threat modeling.*
