# ☸️ Docker + Kubernetes + Argo Workflows

> Docker, K8s y Argo son la columna vertebral de la infraestructura moderna.
> Para el rol de scraping + migración, Docker es 🔴 prioritario, K8s 🟡 medio,
> Argo 🟡 medio. Este archivo cubre los tres con profundidad progresiva.
>
> **Peso en entrevista:** ~20% (Docker es seguro, K8s probable, Argo si mencionan migración)

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Docker — conceptos base | Imagen vs contenedor, ciclo de vida, Dockerfile |
| 2 | Dockerfile avanzado | Multi-stage, distroless, caching de capas, seguridad |
| 3 | Docker Compose | Servicios, depends_on, healthchecks, volúmenes, redes |
| 4 | Docker en producción | Logging drivers, resource limits, seguridad |
| 5 | Kubernetes — conceptos base | Arquitectura, Pods, ciclo de vida |
| 6 | Workloads | Deployments, StatefulSets, Jobs, CronJobs |
| 7 | Networking | Services (ClusterIP, NodePort, LoadBalancer, Headless), Ingress |
| 8 | Configuración | ConfigMaps, Secrets |
| 9 | Health checks | Liveness, Readiness, Startup Probes |
| 10 | Recursos | Requests, Limits, QoS, HPA |
| 11 | Seguridad | RBAC, Service Accounts, Network Policies, Security Contexts |
| 12 | Namespaces | Aislamiento lógico, Resource Quotas |
| 13 | Argo Workflows — conceptos base | Workflow CRD, Templates, Entrypoint |
| 14 | DAGs y Steps | Dependencias, paralelismo, fan-out/fan-in |
| 15 | Iteración dinámica | withItems, withParam, parallelism limits |
| 16 | Artifacts y Parámetros | Pasar datos entre pasos, S3/MinIO |
| 17 | Workflows avanzados | CronWorkflow, Condicionales, Retry, Script templates |
| 18 | Argo CD (GitOps) | Concepto básico, sync strategies |
| 19 | En la entrevista | Frases y conceptos que suman puntos |

---

## 1. 🐳 Docker — conceptos base

📖 **In English:** Docker packages applications into containers — lightweight, portable environments. Containers share the host OS kernel, making them faster than virtual machines. Images are built from Dockerfiles using a layered filesystem.

### 1.1 Imagen vs Contenedor

| Concepto | Qué es |
|:---------|:-------|
| **Imagen** | Plantilla de solo lectura con el sistema de archivos y config. Se construye con `docker build`. |
| **Contenedor** | Instancia en ejecución de una imagen. Tiene su propio filesystem, red, y procesos. Se crea con `docker run`. |

```bash
docker build -t scraper:latest .    # construye imagen
docker run scraper:latest            # crea y ejecuta contenedor
docker ps                            # lista contenedores activos
docker images                        # lista imágenes locales
```

### 1.2 Ciclo de vida de un contenedor

```
CREATED → RUNNING → (exit) → STOPPED → (docker rm) → DESTROYED
              ↓
          PAUSED
```

Cuando el **PID 1** del contenedor termina (el proceso principal), el contenedor se detiene. Si el proceso crashea, el contenedor termina con código de error.

### 1.3 Dockerfile básico para scraper Python

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ .
CMD ["python", "run_scraper.py"]
```

**Cada instrucción crea una capa (layer):** `FROM`, `COPY`, `RUN`, `COPY`, `CMD`. Docker cachea las capas. Si no cambia `requirements.txt`, reusa la capa de `RUN pip install`. Esto acelera builds enormemente.

---

## 2. 🐳 Dockerfile avanzado

📖 **In English:** A production Dockerfile uses multi-stage builds: one stage for building dependencies, a final slim stage for runtime. This keeps images small. Use COPY --from=builder to transfer artifacts between stages.

### 2.1 Multi-stage build

Reduce el tamaño de la imagen final separando el entorno de compilación del de ejecución.

```dockerfile
# === ETAPA 1: BUILDER ===
FROM python:3.12-slim AS builder

# Instalar dependencias de compilación (gcc, make, etc.)
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc libc6-dev && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# === ETAPA 2: PRODUCCIÓN ===
FROM python:3.12-slim

# Copiar solo los paquetes instalados, no los compiladores
COPY --from=builder /root/.local /root/.local
ENV PATH=/root/.local/bin:$PATH

COPY src/ /app/
WORKDIR /app

# Ejecutar como usuario no-root
RUN useradd --create-home scraper
USER scraper

CMD ["python", "run_scraper.py"]
```

**¿Por qué importa?**

- La imagen final no tiene `gcc`, `make`, ni headers de C → menor superficie de ataque
- Pasa de ~1GB a ~200MB
- Build más rápido en CI porque las capas de compilación se cachean

### 2.2 Distroless

Imágenes que contienen solo la app y sus runtime dependencies, **sin shell, sin package manager, sin utilidades**.

```dockerfile
FROM python:3.12-slim AS builder
# ... igual que arriba ...

FROM gcr.io/distroless/python3-debian12
COPY --from=builder /root/.local /root/.local
COPY src/ /app/
WORKDIR /app
ENV PATH=/root/.local/bin:$PATH
CMD ["run_scraper.py"]
```

**Trade-off:** Si necesitás debuggear con `docker exec -it ... bash`, no podés (no hay shell). La contrapartida: si alguien explota tu app, no tiene shell para moverse.

### 2.3 .dockerignore

```dockerignore
__pycache__/
*.pyc
.env
.git/
venv/
.venv/
*.md
tests/
```

Sin esto, mandás todo el contexto (incluyendo entornos virtuales de GBs) al daemon de Docker por cada build.

### 2.4 Caching de capas — orden óptimo

Lo que cambia con MENOS frecuencia va PRIMERO:

```dockerfile
FROM python:3.12-slim

# 1. Sistema base (casi nunca cambia)
RUN apt-get update && apt-get install -y ...

# 2. Dependencias de Python (cambia solo cuando agregás librerías)
COPY requirements.txt .
RUN pip install -r requirements.txt

# 3. Código (cambia TODO el tiempo) — va al final
COPY src/ .

CMD ["python", "run_scraper.py"]
```

**Error común:** poner `COPY src/ .` antes de `RUN pip install`. Cada cambio de código invalida el cache de pip y reinstala todo.

### 2.5 Seguridad

| Práctica | Cómo |
| :--------- | :----- |
| **No ejecutar como root** | `RUN useradd -m scraper` + `USER scraper` |
| **Read-only filesystem** | `--read-only --tmpfs /tmp` (solo escritura a tmpfs) |
| **Eliminar capacidades** | `--cap-drop=ALL --cap-add=NET_BIND_SERVICE` |
| **No incluir secrets en la imagen** | Usar `--secret` de BuildKit o variables de entorno en runtime |
| **Escaneo de vulnerabilidades** | `docker scout quick <image>` |

```dockerfile
# Perfil de seguridad para scraper
FROM python:3.12-slim
RUN useradd -m scraper
COPY --chown=scraper:scraper src/ /app/
WORKDIR /app
USER scraper
CMD ["python", "run_scraper.py"]
```

```bash
# Correr con restricciones
docker run --rm \
  --read-only --tmpfs /tmp \
  --cap-drop=ALL --cap-add=NET_BIND_SERVICE \
  --memory=512m --cpus=1 \
  scraper:latest
```

```mermaid
graph LR
subgraph Build
BASE[python:3.12-slim] --> DEPS[Install dependencies]
DEPS --> TEST[Run tests]
end
TEST -->|✅ tests pass| FINAL[Final image<br/>FROM python:3.12-slim<br/>COPY from builder]
TEST -->|❌ fail| FAILED

subgraph Final Image
FINAL --> USER[USER scraper]
USER --> COPY[COPY src/]
COPY --> HEALTH[HEALTHCHECK]
HEALTH --> CMD["CMD python scraper.py"]
end

style BASE fill:#4A90D9,color:#fff
style FINAL fill:#50B86C,color:#fff
style TEST fill:#E8A838,color:#fff
```

---

## 3. 🐳 Docker Compose

📖 **In English:** Docker Compose defines multi-container applications in a YAML file. Each service gets its own configuration: image, ports, volumes, environment variables, and dependencies. One command starts everything.

### 3.1 Composición típica para scraper

```yaml
services:
  scraper:
    build:
      context: .
      dockerfile: Dockerfile
    depends_on:
      sqlserver:
        condition: service_healthy
    environment:
      - DB_CONNECTION=DRIVER={ODBC Driver 18 for SQL Server};SERVER=sqlserver;DATABASE=scraping;UID=sa;PWD=${SA_PASSWORD}
      - LOG_LEVEL=INFO
    volumes:
      - ./logs:/app/logs
      - ./html_raw:/app/html_raw
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:8000/health')"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=${SA_PASSWORD}
      - MSSQL_PID=Developer
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
    healthcheck:
      test: /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "${SA_PASSWORD}" -C -Q "SELECT 1" || exit 1
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s

volumes:
  sqlserver-data:
```

### 3.2 Healthchecks

Un healthcheck le dice a Docker si el proceso **realmente** está funcionando, no solo si el PID 1 sigue vivo.

```yaml
healthcheck:
  test: ["CMD", "python", "-c", "import requests; r=requests.get('http://localhost:8000/health'); assert r.status_code==200"]
  interval: 30s    # cada 30 segundos
  timeout: 10s      # timeout de cada chequeo
  retries: 3        # 3 fallos seguidos = unhealthy
  start_period: 10s # esperar 10s antes del primer chequeo
```

### 3.3 Volúmenes

| Tipo | Cómo se declara | Persistencia | Uso |
| :----- | :---------------- | :------------- | :---- |
| **Named volume** | `volumes: sqlserver-data:` | ✅ Persiste entre `up/down` | Bases de datos, datos que no querés perder |
| **Bind mount** | `./logs:/app/logs` | ✅ Escribe en el host | Logs que querés ver desde afuera, HTML raw |
| **tmpfs** | `--tmpfs /tmp` | ❌ Se borra al detener | Caché temporal, archivos efímeros |

### 3.4 Redes

Por defecto Docker Compose crea una red interna. Los servicios se ven por nombre de servicio.

```yaml
services:
  scraper:
    networks:
      - backend
  sqlserver:
    networks:
      - backend

networks:
  backend:
    driver: bridge
```

**Tip:** No expongas SQL Server al host (`ports: 1433:1433`) en producción. Solo los servicios internos deberían alcanzarlo.

### 3.5 Variables de entorno

Usá un archivo `.env` para no hardcodear credenciales:

```bash
# .env (no se commitear)
SA_PASSWORD=Str0ngP@ssw0rd!
DB_CONNECTION=...
LOG_LEVEL=DEBUG
```

```yaml
# docker-compose.yml
services:
  scraper:
    env_file:
      - .env
```

**⚠️  Agregá `.env` al `.gitignore`.**

---

## 4. 🐳 Docker en producción

📖 **In English:** Production Docker practices include: running as non-root user, setting resource limits (memory/CPU), health checks, logging to stdout, and using read-only root filesystems for security.

### 4.1 Logging drivers

| Driver | Qué hace | Cuándo usarlo |
| :------- | :--------- | :-------------- |
| `json-file` | Escribe a archivo JSON (default) | Desarrollo local |
| `syslog` | Manda logs a syslog | Legacy |
| `fluentd` | Manda logs a fluentd | Cuando usás EFK stack |
| `gelf` | Manda logs a Graylog/Logstash | Centralización |
| `loki` | Manda logs a Grafana Loki | Stack Grafana |

```bash
docker run --log-driver loki --log-opt loki-url="http://loki:3100/loki/api/v1/push" scraper
```

### 4.2 Resource limits

Siempre limitá memoria y CPU de los scrapers para que un container defectuoso no tumbe todo el host:

```bash
docker run --memory=512m --memory-reservation=256m --cpus=1.0 scraper
```

| Flag | Qué hace |
| :----- | :--------- |
| `--memory` | Máximo absoluto de RAM. Si lo pasa → OOMKilled |
| `--memory-reservation` | Mínimo garantizado (soft limit) |
| `--cpus` | Núcleos de CPU (1.0 = 1 core, 0.5 = medio core) |

### 4.3 Docker en K8s vs standalone

En desarrollo usás Docker standalone. En producción el orquestador (K8s) maneja:

- Ciclo de vida de contenedores
- Networking entre servicios
- Escalado horizontal
- Healthchecks (Liveness/Readiness)
- Secret management
- Load balancing

**Docker Compose queda solo para desarrollo local.** En producción va K8s.

---

## 5. ☸️ Kubernetes — conceptos base

📖 **In English:** Kubernetes orchestrates containers across a cluster. A Pod is the smallest unit — one or more containers. Nodes are the worker machines. The control plane manages scheduling, scaling, and health.

### 5.1 Arquitectura

```
┌─────────────────────────────────────────┐
│           Control Plane (Master)         │
│  ┌──────┐  ┌──────────┐  ┌───────────┐  │
│  │ etcd │  │ API Server│  │ Scheduler  │  │
│  └──────┘  └──────────┘  └───────────┘  │
│  ┌──────────────┐  ┌──────────────────┐  │
│  │Controller Mgr │  │   Cloud Manager  │  │
│  └──────────────┘  └──────────────────┘  │
├─────────────────────────────────────────┤
│              Node (Worker)               │
│  ┌────────┐  ┌──────────────────────┐   │
│  │ Kubelet│  │     Kube-proxy       │   │
│  └────────┘  └──────────────────────┘   │
│  ┌──────────────────────────────────┐   │
│  │     Pods (containers)           │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

| Componente | Rol |
| :----------- | :---- |
| **etcd** | Base de datos clave-valor — almacena el estado del clúster |
| **API Server** | Puerta de entrada. `kubectl` habla con él |
| **Scheduler** | Decide en qué nodo corre cada Pod |
| **Controller Manager** | Asegura que el estado actual coincida con el deseado |
| **Kubelet** | Agente en cada nodo — arranca y monitorea contenedores |
| **Kube-proxy** | Maneja las reglas de red (Services) |

### 5.2 Pods

El Pod es la unidad más chica en K8s. Uno o más contenedores que comparten red y almacenamiento.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scraper-pod
  labels:
    app: scraper
    source: boletin-oficial
spec:
  containers:
    - name: scraper
      image: scraper:latest
      ports:
        - containerPort: 8000
      env:
        - name: LOG_LEVEL
          value: "INFO"
```

**Ciclo de vida del Pod:**

```
Pending → ContainerCreating → Running → Succeeded/Failed
                ↓
            CrashLoopBackOff (si se reinicia constantemente)
```

**Comandos esenciales:**

```bash
kubectl get pods                              # lista pods
kubectl get pods -w                           # watch (live updates)
kubectl logs scraper-pod                      # logs
kubectl logs -f scraper-pod                   # follow logs
kubectl describe pod scraper-pod              # info detallada + eventos
kubectl exec -it scraper-pod -- sh            # shell dentro del pod
kubectl port-forward pod/scraper-pod 8000:8000 # exponer puerto local
```

### 5.3 Init Containers

Contenedores que corren **antes** del contenedor principal y deben terminar exitosamente antes de que arranque el principal.

```yaml
spec:
  initContainers:
    - name: init-sql
      image: busybox
      command: ['sh', '-c', 'until nc -z sqlserver 1433; do sleep 2; done']
  containers:
    - name: scraper
      image: scraper:latest
```

**¿Para qué sirve en scraping?**

- Esperar a que SQL Server esté listo antes de arrancar el scraper
- Descargar archivos de configuración inicial
- Validar que las credenciales de DB sean correctas
- Correr migraciones de esquema

---

## 6. ☸️ Workloads

📖 **In English:** Kubernetes workloads include: Pods (single units), Deployments (replicated, rolling updates), StatefulSets (stateful apps), DaemonSets (one per node), Jobs (run to completion), and CronJobs (scheduled).

### 6.1 Deployment

El recurso más común. Mantiene N réplicas de un Pod y maneja actualizaciones.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scraper-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: scraper-api
  template:
    metadata:
      labels:
        app: scraper-api
    spec:
      containers:
        - name: api
          image: scraper-api:latest
          ports:
            - containerPort: 8000
```

**Estrategias de rollout:**

| Estrategia | Cómo funciona | Cuándo usarla |
|:-----------|:--------------|:--------------|
| **RollingUpdate** (default) | Reemplaza pods de a uno | Scrapers stateless |
| **Recreate** | Mata todos los pods, crea los nuevos **después** | Cuando solo puede haber 1 versión a la vez |

**Comandos:**

```bash
kubectl rollout status deployment/scraper-api       # ver progreso
kubectl rollout undo deployment/scraper-api          # rollback
kubectl rollout history deployment/scraper-api       # historial de versiones
```

### 6.2 StatefulSet

Para aplicaciones que necesitan **identidad estable** (nombre de host fijo, almacenamiento persistente por réplica). Los pods se llaman `nombre-0`, `nombre-1`, etc.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: sqlserver
spec:
  serviceName: sqlserver-headless
  replicas: 1
  selector:
    matchLabels:
      app: sqlserver
  template:
    metadata:
      labels:
        app: sqlserver
    spec:
      containers:
        - name: sqlserver
          image: mcr.microsoft.com/mssql/server:2022-latest
          volumeMounts:
            - name: data
              mountPath: /var/opt/mssql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 20Gi
```

**En scraping:** SQL Server, Kafka, Redis → StatefulSet. Los scrapers stateless → Deployment.

### 6.3 Job

Ejecuta N pods que corren una vez y terminan. Cuando terminan exitosamente → `Completed`.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: scraper-once
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 3
  activeDeadlineSeconds: 300
  template:
    spec:
      containers:
        - name: scraper
          image: scraper:latest
          command: ["python", "scrape_fuente_x.py"]
      restartPolicy: Never
```

| Campo | Qué hace |
| :------ | :--------- |
| `completions` | Cuántos pods deben terminar exitosamente |
| `parallelism` | Cuántos pods corren en paralelo |
| `backoffLimit` | Cuántas veces reintentar antes de marcar Failed |
| `activeDeadlineSeconds` | Timeout total del Job |

### 6.4 CronJob ⭐

Un Job scheduleado. **El recurso más importante para scraping.**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scraper-boletin
spec:
  schedule: "0 8 * * *"       # todos los días 8am
  timeZone: "America/Argentina/Buenos_Aires"
  concurrencyPolicy: Forbid    # no ejecutar si el anterior sigue corriendo
  startingDeadlineSeconds: 600 # si no arrancó en 10 min, saltar
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: scraper
              image: scraper:latest
              env:
                - name: SOURCE_URL
                  value: "https://boletinoficial.gob.ar"
              resources:
                requests:
                  memory: "256Mi"
                  cpu: "250m"
                limits:
                  memory: "512Mi"
                  cpu: "500m"
          restartPolicy: Never
```

**Patrón clave:** cada fuente = un CronJob independiente. Una falla no afecta a las demás.

**ConcurrencyPolicy:**

| Valor | Qué hace |
| :------ | :--------- |
| `Allow` (default) | Permite solaparse (peligroso) |
| `Forbid` | Si el anterior sigue corriendo, salta esta ejecución ⭐ |
| `Replace` | Mata el anterior y arranca este |

```mermaid
graph TD
subgraph Kubernetes Cluster
subgraph Namespace: scraper
ING[Ingress
scraper.miempresa.com] --> SVC[Service
ClusterIP:80]
SVC --> DEPLOY[Deployment
replicas: 3]

subgraph Pod
CONT1[Container: scraper
image: scraper:1.0
ports: [8000]]
CONT2[Sidecar: fluent-bit
logs → Loki]
end

DEPLOY --> Pod

CM[ConfigMap
fuentes.yaml] --> Pod
SECRET[Secret
DB_PASSWORD] --> Pod
end

subgraph Monitoring
PROM[Prometheus
metrics scrape]
GRA[Grafana
dashboard]
end

CONT1 -->|/metrics| PROM
PROM --> GRA

subgraph Data
DB[(SQL Server
External)]
end

CONT1 --> DB
end

style ING fill:#E8A838,color:#fff
style DEPLOY fill:#4A90D9,color:#fff
style CONT1 fill:#5BA0E9,color:#fff
style DB fill:#7B68EE,color:#fff
```

---

## 7. ☸️ Networking

📖 **In English:** Services expose Pods to the network: ClusterIP (internal), NodePort (node-level port), LoadBalancer (cloud LB). Ingress provides HTTP routing with host/path-based rules and TLS termination.

### 7.1 Services

Un Service es una IP fija y balanceo de carga interno para un conjunto de Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sqlserver
spec:
  selector:
    app: sqlserver
  ports:
    - port: 1433
      targetPort: 1433
  type: ClusterIP
```

| Type | Accesible desde | Para qué |
| :----- | :---------------- | :--------- |
| **ClusterIP** | Interno del clúster | Comunicación entre servicios (default) |
| **NodePort** | Desde afuera del clúster (`<node-ip>:<puerto>`) | Desarrollo, debugging |
| **LoadBalancer** | Desde internet (crea un LB en el cloud) | Exponer APIs al exterior |
| **Headless** (`clusterIP: None`) | DNS directo a pods individuales | StatefulSets, Kafka, SB de datos |

### 7.2 Ingress

Expone servicios HTTP/HTTPS al exterior con reglas de ruteo.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "10r/m"
spec:
  rules:
    - host: scraper-api.midominio.com
      http:
        paths:
          - path: /api/v1
            pathType: Prefix
            backend:
              service:
                name: scraper-api
                port:
                  number: 8000
```

---

## 8. ☸️ Configuración

📖 **In English:** ConfigMaps store non-sensitive configuration (YAML files, environment variables). Secrets store sensitive data (passwords, API keys). Both are mounted as volumes or environment variables in Pods.

### 8.1 ConfigMap

Para config no sensible (URLs, selectors, umbrales):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scraper-config
data:
  SOURCE_URL: "https://boletinoficial.gob.ar"
  TIMEOUT_SECONDS: "30"
  MAX_RETRIES: "3"
  EXPECTED_STRUCTURE: |
    {"table#resultados": 1, "tr.fila-dato": 20}
```

```yaml
# En el Pod
envFrom:
  - configMapRef:
      name: scraper-config
```

### 8.2 Secret

Para credenciales (base64 encodeado, pero no es cifrado real — usar SOPS/SealedSecrets/Vault para producción):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
stringData:
  DB_USER: sa
  DB_PASSWORD: Str0ngP@ssw0rd!
```

```yaml
# En el Pod
env:
  - name: DB_USER
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_USER
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_PASSWORD
```

**Nunca** pongas secrets en el ConfigMap. Los ConfigMap no están diseñados para datos sensibles.

---

## 9. ☸️ Health checks (Probes)

📖 **In English:** Kubernetes probes check container health: liveness (is it alive? restart if dead), readiness (is it ready to serve traffic?), startup (has it finished initializing?). Use HTTP endpoints like /healthz and /readyz.

K8s tiene **tres** tipos de probes. Son tu defensa contra scrapers trabados.

### 9.1 LivenessProbe

¿El contenedor sigue vivo? Si falla → K8s lo reinicia.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 15
  periodSeconds: 20
  failureThreshold: 3
```

**Para scraper:** si el event loop de asyncio colapsa (deadlock silencioso), la liveness lo detecta y reinicia.

### 9.2 ReadinessProbe

¿El contenedor está listo para recibir tráfico? Si falla → lo saca del Service (no recibe requests) pero no lo reinicia.

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
```

**Para scraper:** si la base de datos está caída, readiness falla y el scraper deja de recibir trabajo hasta que se recupere.

### 9.3 StartupProbe

Para apps que arrancan lento. Reemplaza el `initialDelaySeconds` de liveness durante el arranque.

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 30   # 5s * 30 = 150s de tiempo para arrancar
```

### 9.4 Diferencia clave

```
Liveness fail → KILL → Pod restart
Readiness fail → REMOVE FROM SERVICE → no recibe tráfico (pero sigue vivo)
Startup fail → KILL (pero da más tiempo que liveness)
```

---

## 10. ☸️ Recursos y escalado

📖 **In English:** Resource requests guarantee minimum resources, limits cap maximum usage. Horizontal Pod Autoscaler (HPA) automatically scales replicas based on CPU/memory or custom metrics.

### 10.1 Requests vs Limits

| Concepto | Qué es |
|:---------|:-------|
| **requests** | Cantidad **garantizada**. K8s schedulea el pod solo en nodos con esa capacidad disponible. |
| **limits** | Máximo que puede usar. Si pasa limits → OOMKilled (memoria) o throttled (CPU). |

```yaml
resources:
  requests:
    memory: "256Mi"   # mínimo garantizado
    cpu: "250m"       # 1/4 de core (1000m = 1 core)
  limits:
    memory: "512Mi"   # si pasa → OOMKilled
    cpu: "500m"       # 1/2 core, si pasa → throttled
```

### 10.2 QoS Classes

K8s clasifica los pods según cómo definen requests/limits:

| QoS | Cómo se define | Comportamiento ante presión |
| :---- | :---------------- | :---------------------------- |
| **Guaranteed** | requests == limits | Último en ser liquidado |
| **Burstable** | requests < limits | Prioridad media |
| **BestEffort** | sin requests ni limits | **Primero en ser liquidado** |

**En scraping:** poné requests == limits (Guaranteed) para los servicios críticos (API, DB). Poné requests bajos y limits generosos (Burstable) para scrapers, así si un nodo tiene presión, los scrapers son los primeros en caer.

### 10.3 HPA (Horizontal Pod Autoscaler)

Escala automáticamente la cantidad de réplicas según métricas.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: scraper-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: scraper-worker
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**Patrón para scraping con colas:**

```yaml
  - type: Pods
    pods:
      metric:
        name: queue_depth
      target:
        type: AverageValue
        averageValue: 100
```

Cuando la cola supera 100 mensajes pendientes, K8s escala. Cuando baja, desescala.

---

## 11. ☸️ Seguridad

📖 **In English:** Security best practices: ServiceAccounts for Pod identity, RBAC for access control, NetworkPolicies for traffic rules, PodSecurityContexts for OS-level settings, and secrets encryption at rest.

### 11.1 RBAC (Role-Based Access Control)

Controla qué puede hacer cada Pod dentro de K8s.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: scraper-sa
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: scraper-role
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: scraper-binding
subjects:
  - kind: ServiceAccount
    name: scraper-sa
roleRef:
  kind: Role
  name: scraper-role
  apiGroup: rbac.authorization.k8s.io
```

**Principio de menor privilegio:** el scraper solo necesita leer sus propios pods y logs, no crear deployments ni acceder a secrets de otros namespaces.

### 11.2 Network Policies

Aísla qué tráfico puede entrar/salir de los pods.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: scraper-isolation
spec:
  podSelector:
    matchLabels:
      app: scraper
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: argo
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: sqlserver
      ports:
        - port: 1433
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 192.168.0.0/16
```

Esto asegura que:

- Solo Argo puede triggerear scrapers (ingress)
- Los scrapers solo hablan con SQL Server (egress)
- Los scrapers pueden salir a internet para scrapear, pero no a la red interna corporativa

### 11.3 Security Context

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1001
    fsGroup: 1001
  containers:
    - name: scraper
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

---

## 12. ☸️ Namespaces

📖 **In English:** Namespaces partition a cluster into virtual sub-clusters. Use them to separate environments (dev/staging/prod) or teams. ResourceQuotas and LimitRanges enforce namespace-level constraints.

Los namespaces son **muros lógicos** dentro del clúster.

```bash
kubectl get namespaces
kubectl create namespace scrapers
kubectl config set-context --current --namespace=scrapers
```

**Estrategia para scraping:**

```
┌─────────────────────────────────────┐
│         scrapers namespace          │
│  CronJob-boletin  CronJob-precios   │
│  Deployment-api                      │
│  ConfigMap, Secret                   │
│  NetworkPolicy: aislado              │
├─────────────────────────────────────┤
│         databases namespace         │
│  StatefulSet-sqlserver              │
│  StatefulSet-redis                  │
├─────────────────────────────────────┤
│         argo namespace              │
│  Workflow-controller                │
│  CronWorkflows                      │
└─────────────────────────────────────┘
```

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: scraper-quota
  namespace: scrapers
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    count/jobs.batch: "50"
```

---

## 13. 🚀 Argo Workflows — conceptos base

📖 **In English:** Argo Workflows runs DAG-based workflows on Kubernetes. Each step is a container. Workflows are defined in YAML with templates, steps, and DAG dependencies. Argo handles scheduling, retries, and artifacts.

### 13.1 ¿Qué es y por qué arranca después de CronJobs?

Argo Workflows es un motor de orquestación nativo de K8s. Cada paso del workflow es **un contenedor independiente**. A diferencia de un CronJob de K8s (que ejecuta un solo contenedor), Argo puede ejecutar DAGs complejos con dependencias, paralelismo y paso de datos entre pasos.

**¿CronJob vs CronWorkflow?**

| Situación | Usá |
| :----------- | :---- |
| "Corré este scraper una vez por hora" | CronJob de K8s ✅ |
| "Corré scraper → validar → transformar → cargar → notificar" | CronWorkflow de Argo ⭐ |
| "Necesito que corran 50 scrapers en paralelo según URLs descubiertas dinámicamente" | Argo con withParam ⭐ |
| "Quiero que si falla validación, no cargue los datos" | Argo DAG con dependencias |

### 13.2 Estructura de un Workflow

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: scraper-flow-    # nombre se genera automáticamente
spec:
  entrypoint: main               # template de arranque

  templates:
    - name: main
      dag:
        tasks:
          - name: fetch
            template: fetch-html
          - name: parse
            template: parse-html
            dependencies: [fetch]

    - name: fetch-html
      container:
        image: python:3.12-slim
        command: [python, -c, "print('fetching...')"]
```

**Componentes clave:**

| Componente | Qué es |
| :----------- | :------- |
| **entrypoint** | Qué template se ejecuta primero |
| **templates** | La lista de "funciones" del workflow |
| **dag:** | Define tareas con dependencias (grafo acíclico) |
| **steps:** | Define tareas secuenciales o paralelas |
| **container:** | Qué container corre cada paso |

### 13.3 Instalación local con minikube/k3d

```bash
# Instalar argo CLI
curl -sLO https://github.com/argoproj/argo-workflows/releases/latest/download/argo-linux-amd64.gz
gunzip argo-linux-amd64.gz
chmod +x argo-linux-amd64
sudo mv argo-linux-amd64 /usr/local/bin/argo

# Instalar en el clúster
kubectl create namespace argo
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/latest/download/install.yaml

# Port-forward para ver la UI
kubectl -n argo port-forward deployment/argo-server 2746:2746
# UI: https://localhost:2746
```

---

## 14. 🚀 DAGs y Steps

📖 **In English:** Argo supports two execution modes: steps (sequential/parallel within a step group) and DAG (full directed acyclic graph with dependencies). DAGs automatically resolve execution order from dependencies.

### 14.1 DAG Template (recomendado)

Las dependencias se declaran explícitamente. Argo ejecuta en paralelo todo lo que no está bloqueado.

```yaml
templates:
  - name: main
    dag:
      tasks:
        - name: discover
          template: discover-links          # corre primero

        - name: scrape-section-a            # corre DESPUÉS de discover
          template: scraper-worker
          dependencies: [discover]

        - name: scrape-section-b            # corre EN PARALELO con scrape-section-a
          template: scraper-worker
          dependencies: [discover]

        - name: consolidate                 # corre DESPUÉS de A y B
          template: consolidate-data
          dependencies: [scrape-section-a, scrape-section-b]

        - name: load                        # corre DESPUÉS de consolidate
          template: load-to-sql
          dependencies: [consolidate]

        - name: notify                      # corre SIEMPRE, incluso si load falla
          template: notify-result
          dependencies: [consolidate]
```

```
discover
    ├── scrape-section-a ──┐
    └── scrape-section-b ──┼── consolidate ── load ── notify (si falla load igual)
                          └── (si A falla, consolidate no corre)
```

### 14.2 Steps Template

Alternativa más lineal, con sintaxis de pasos secuenciales/paralelos.

```yaml
templates:
  - name: main
    steps:
      - - name: fetch                        # paso secuencial
          template: fetch-html
      - - name: parse                        # otro paso secuencial
          template: parse-html
      - - name: validate                     # estos dos en paralelo
          template: validate-schema
        - name: validate-quality
          template: validate-quality
      - - name: load                         # secuencial después de paralelo
          template: load-to-sql
```

### 14.3 continueOnFail

A veces querés que el workflow siga aunque un paso falle:

```yaml
- name: notify
  template: send-alert
  dependencies: [load]
  continueOn:
    failed: true       # correr aunque load haya fallado
```

```mermaid
graph LR
    START[Start] --> DISCOVER[Discover URLs<br/>python discover.py]
    DISCOVER -->|Lista de URLs| SC1[Scrape URL 1]
    DISCOVER --> SC2[Scrape URL 2]
    DISCOVER --> SC3[Scrape URL N...]

    SC1 --> PARSE1[Parse & Validate]
    SC2 --> PARSE2[Parse & Validate]
    SC3 --> PARSE3[Parse & Validate]

    PARSE1 --> LOAD[Load → SQL Server<br/>withParam merge]
    PARSE2 --> LOAD
    PARSE3 --> LOAD

    LOAD --> NOTIFY[Notify: Slack]
    NOTIFY --> DONE[Done ✅]

    style START fill:#4A90D9,color:#fff
    style DISCOVER fill:#E8A838,color:#fff
    style LOAD fill:#50B86C,color:#fff
    style DONE fill:#50B86C,color:#fff
```

---

## 15. 🚀 Iteración dinámica (withParam)

📖 **In English:** withParam and withItems allow dynamic fan-out — running the same template with different parameters. The parameters come from a JSON list produced by a previous step.

### 15.1 El problema

Tenés que scrapear 100 URLs que se descubren dinámicamente. No sabés cuáles son hasta que corre el paso "discover". No podés hardcodear las 100 tareas en el YAML.

### 15.2 La solución: withParam

El paso "discover" escupe un JSON array por stdout. Argo lo captura e instancia **un contenedor por cada elemento del array**.

```yaml
templates:
  - name: discover-links
    script:
      image: python:3.12-slim
      command: [python]
      source: |
        import json
        # Simula descubrimiento de URLs
        urls = [
            "https://ejemplo.com/categoria/1",
            "https://ejemplo.com/categoria/2",
            "https://ejemplo.com/categoria/3"
        ]
        print(json.dumps(urls))    # ← esto es el output del paso

  - name: scraper-worker
    inputs:
      parameters:
        - name: url
    container:
      image: scraper:latest
      command: [python, scrape.py]
      args: ["{{inputs.parameters.url}}"]

  - name: main
    dag:
      tasks:
        - name: discover
          template: discover-links

        - name: scrape-all
          template: scraper-worker
          depends: discover
          arguments:
            parameters:
              - name: url
                value: "{{item}}"                    # ← item del array
          withParam: "{{tasks.discover.outputs.result}}"  # ← el array JSON
```

Cuando `discover-links` devuelve `["url1", "url2", "url3"]`, Argo lanza **3 contenedores** en paralelo, cada uno con una URL distinta.

### 15.3 withItems (hardcodeado)

Una versión estática de `withParam`. Usalo cuando las URLs son conocidas de antemano.

```yaml
- name: scrape-all
  template: scraper-worker
  arguments:
    parameters:
      - name: url
        value: "{{item}}"
  withItems:                         # array hardcodeado
    - "https://ejemplo.com/1"
    - "https://ejemplo.com/2"
    - "https://ejemplo.com/3"
```

### 15.4 Limitar paralelismo

Con 500 URLs, no querés que Argo lance 500 contenedores simultáneos (clúster se infarta).

```yaml
- name: scrape-all
  template: scraper-worker
  withParam: "{{tasks.discover.outputs.result}}"
  parallelism: 10     # ← máximo 10 contenedores simultáneos
```

---

## 16. 🚀 Artifacts y Parámetros

📖 **In English:** Artifacts pass files between workflow steps (stored in S3/MinIO). Parameters pass small data values as strings. Use artifacts for large outputs like HTML files or datasets.

### 16.1 Parámetros (para datos chicos)

Los parámetros pasan texto (hasta ~256KB). Ideales para JSON de configuración, URLs, IDs.

```yaml
- name: discover
  template: discover-links
  outputs:
    parameters:
      - name: urls
        valueFrom:
          path: /tmp/urls.json    # lee de un archivo en el container

- name: scrape-all
  template: scraper-worker
  arguments:
    parameters:
      - name: url
        value: "{{item}}"
  withParam: "{{tasks.discover.outputs.parameters.urls}}"
```

### 16.2 Artifacts (para datos grandes)

Cuando un paso produce 500MB de raw HTML, los parámetros no alcanzan. Usá **artifacts** — Argo los sube a S3/MinIO/GCS automáticamente.

```yaml
# Configurar repositorio de artifacts (en el controller o en el workflow)
spec:
  artifactRepository:
    archiveLogs: true
    s3:
      bucket: argo-artifacts
      endpoint: minio.argo.svc.cluster.local:9000
      accessKeySecret:
        name: minio-credentials
        key: access-key
      secretKeySecret:
        name: minio-credentials
        key: secret-key
```

```yaml
- name: scrape-html
  template: scraper-worker
  outputs:
    artifacts:
      - name: raw-html
        path: /output/html/    # directorio completo
        archive:
          tar:
            compression: gzip  # comprime antes de subir

- name: parse-html
  template: parser
  inputs:
    artifacts:
      - name: raw-html
        path: /input/html/    # Argo descarga automáticamente antes de ejecutar
        from: "{{tasks.scrape-html.outputs.artifacts.raw-html}}"
```

**Flujo completo:**

```
Container A guarda HTML en /output/html/
  → Argo lo comprime y sube a S3 como artifact
  → Container B arranca
  → Argo descarga el artifact de S3 a /input/html/
  → Container B procesa el HTML
```

---

## 17. 🚀 Workflows avanzados

📖 **In English:** Advanced patterns: looping (withParam), conditional execution (when), error handling (continueOn, retryStrategy), recursion (workflows calling themselves), and workflow templates for reuse.

### 17.1 CronWorkflow

Equivalente a CronJob pero con toda la potencia de Argo (DAGs, artifacts, etc.).

```yaml
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: scraper-diario
spec:
  schedule: "0 8 * * *"              # 8am todos los días
  timezone: "America/Argentina/Buenos_Aires"
  concurrencyPolicy: "Forbid"        # no solaparse
  startingDeadlineSeconds: 600       # si no arrancó en 10 min, saltar
  workflowSpec:
    entrypoint: main
    templates:
      - name: main
        dag:
          tasks:
            - name: fetch
              template: fetch-html
            - name: parse
              template: parse-html
              dependencies: [fetch]
            - name: load
              template: load-to-sql
              dependencies: [parse]

      - name: fetch-html
        container:
          image: scraper:latest
      # ... resto de templates
```

### 17.2 Condicionales

```yaml
- name: load-to-sql
  container:
    image: python:3.12-slim
    command: [python, -c, load_data.py]
  when: "{{tasks.validate.outputs.result}} == true"   # solo corre si validación pasó
```

### 17.3 Retry strategy

```yaml
- name: fetch-html
  retryStrategy:
    limit: 3
    retryPolicy: "Always"              # retry incluso si el container falló
    backoff:
      duration: "10s"                  # espera inicial
      factor: 2                        # multiplicador (10s → 20s → 40s)
      maxDuration: "60s"               # nunca más de 60s entre retries
  container:
    image: scraper:latest
```

### 17.4 Script templates (Python inline)

Ejecutá código Python sin necesidad de una imagen Docker externa:

```yaml
- name: discover-links
  script:
    image: python:3.12-slim
    command: [python]
    source: |
      import json, requests
      response = requests.get("https://api.ejemplo.com/links")
      links = [item["url"] for item in response.json()]
      print(json.dumps(links))           # → output del paso
```

Ideal para pasos "livianos" que no necesitan dependencias pesadas.

### 17.5 Recursion (Workflow of Workflows)

Un workflow que lanza otros workflows (útil para batch recursivo):

```yaml
- name: process-batch
  templateRef:
    name: scraper-template
    template: main
  arguments:
    parameters:
      - name: batch
        value: "{{item}}"
  withParam: "{{tasks.split-batch.outputs.result}}"
```

---

## 18. 🚀 Argo CD (GitOps)

📖 **In English:** Argo CD implements GitOps — the Git repository is the source of truth for Kubernetes manifests. Changes are synced automatically or manually. Provides UI, rollback, and drift detection.

### 18.1 ¿Qué es GitOps?

El estado deseado del clúster está en Git. Argo CD sincroniza automáticamente.

```
Git (manifiestos YAML) → Argo CD → K8s (estado actual)
       ↑                         ↓
   Pull Request              Drift detection (si alguien cambia algo a mano, Argo lo revierte)
```

### 18.2 Conceptos básicos

| Concepto | Qué es |
| :--------- | :------- |
| **Application** | Un conjunto de recursos K8s definidos en Git |
| **Sync** | Aplicar los cambios de Git al clúster |
| **Auto-sync** | Sincronización automática cuando cambia Git |
| **Health** | Argo verifica que los recursos estén saludables |
| **Drift** | Diferencia entre Git y el estado actual del clúster |

### 18.3 Ejemplo Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: scraper-prod
spec:
  project: default
  source:
    repoURL: https://github.com/leand/scraper-infra.git
    targetRevision: main
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: scrapers
  syncPolicy:
    automated:
      prune: true       # eliminar recursos que ya no están en Git
      selfHeal: true    # revertir cambios manuales al estado de Git
```

---

## 19. 🎯 En la entrevista

📖 **In English:** For the interview: explain Docker multi-stage builds, Kubernetes Pod/Deployment/Service model, and Argo DAGs. Show you understand when to use each tool and the trade-offs involved.

### Conceptos que muestran seniority

En vez de definiciones de manual, decí cosas que muestren experiencia real:

| Decí esto... | Muestra que... |
| :------------- | :--------------- |
| _"Cada fuente de datos es un CronJob independiente. Si una falla, no casca a las demás."_ | Pensaste en aislamiento de fallos |
| _"Los scrapers corren con QoS Burstable — requests bajos, limits generosos — para que sean los primeros en caer si el nodo tiene presión."_ | Entendés QoS classes |
| _"Uso init containers para esperar a que SQL Server esté listo."_ | Resolviste dependencias de arranque |
| _"El Dockerfile multi-stage baja la imagen de 1GB a 200MB. Menos superficie de ataque."_ | Pensaste en seguridad y performance |
| _"Con Argo withParam, el scraper descubre URLs dinámicamente y lanza un container por cada una, limitando parallellism a 10."_ | Entendés orquestación real |
| _"La LivenessProbe detecta si el event loop de asyncio colapsó y reinicia el pod."_ | Sabés debuggear problemas reales |
| _"Uso NetworkPolicy para aislar los scrapers: solo hablan con SQL Server y salen a internet, no tocan la red interna."_ | Pensaste en seguridad de red |
| _"Argo CD con auto-sync y self-heal. Si alguien hace kubectl edit a mano, Arlo revierte al estado de Git en segundos."_ | Entendés GitOps |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
| :--------- | :----------------- |
| ¿StatefulSet vs Deployment para scraper? | Scraper es stateless → Deployment. StatefulSet solo si necesitás identidad de red estable + almacenamiento persistente por réplica. |
| ¿Cómo calculás requests/limits? | Mido con `kubectl top pods` en producción durante una semana. Pongo requests con P50 (mediana) y limits con P95. Para scrapers nuevos, arranco con 256Mi/512Mi. |
| ¿Cómo debuggeás un pod en CrashLoopBackOff? | `kubectl logs previous-pod` para ver logs del intento anterior. `kubectl describe pod` para ver eventos. Si no alcanza, `kubectl debug` para levantar un sidecar efímero. |
| ¿Cuándo preferís Argo sobre un CronJob simple? | Cuando hay dependencias entre pasos, paralelismo dinámico (withParam), o necesita pasar artifacts pesados entre pasos. Para "scraper → DB" alcanza CronJob. |

---

> **Resumen:** Docker es el piso — sabés dockerizar aplicaciones Python, componer servicios y entender el ciclo de vida. K8s es la pared — sabés deployar, configurar y monitorear scrapers en un clúster. Argo es el techo — orquestás pipelines complejos que se autogestionan. Para la entrevista: Docker 🔴, K8s 🟡, Argo 🟡.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
| --------- | --------- | --------- |
| container | contenedor | Docker container runtime |
| image | imagen | Docker image (blueprint for a container) |
| pod | pod | smallest K8s deployable unit |
| deployment | despliegue | K8s Deployment managing replicas |
| service | servicio | K8s Service for networking |
| ingress | entrada / ingreso | K8s Ingress — external HTTP access |
| workflow | flujo de trabajo | Argo Workflow DAG |
| cronjob | tarea programada | K8s CronJob — scheduled job |

    ---
    
    ## 20. 🐛 Debugging Containers & K8s en producción
    
    📖 **In English:** Kubernetes debugging is about finding information, not guessing. Use the right command for each layer.
    
    ### 20.1 El árbol de decisión de debugging en K8s
    
    ```
    ¿El Pod está corriendo?
    ├── NO → kubectl describe pod → Events: ¿CrashLoopBackOff? ¿ImagePullBackOff?
    │       ├── CrashLoopBackOff → kubectl logs pod-name --previous
    │       ├── ImagePullBackOff → revisar nombre de imagen, registry credentials
    │       ├── Pending → kubectl describe pod → ¿Insufficient memory/cpu?
    │       └── ErrImageNeverPull → revisar imagePullPolicy
    │
    └── SÍ → ¿Responde?
            ├── kubectl exec -it pod-name -- /bin/bash
            ├── kubectl port-forward pod-name 8080:8080 → curl localhost:8080/health
            └── kubectl logs pod-name --tail=100 -f
    ```
    
    ### 20.2 Los comandos que tenés que saber de memoria
    
    | Comando | Para qué |
    |:--------|:---------|
    | `kubectl get pods -n namespace` | Ver estado de todos los pods |
    | `kubectl describe pod name` | Ver eventos (por qué no arranca, por qué se reinicia) |
    | `kubectl logs pod-name -n namespace --tail=50` | Últimas 50 líneas de log |
    | `kubectl logs pod-name --previous` | Log del intento ANTERIOR (cuando está CrashLoopBackOff) |
    | `kubectl exec -it pod-name -- /bin/bash` | Shell dentro del pod |
    | `kubectl port-forward pod-name 8080:8080` | Exponer un puerto localmente para debuggear |
    | `kubectl top pod pod-name -n namespace` | CPU/memoria actual del pod |
    | `kubectl get events -n namespace --sort-by='.lastTimestamp'` | Eventos recientes del namespace |
    
    ### 20.3 Debugging de CrashLoopBackOff
    
    Es el error más común. El pod arranca, crashea, K8s lo reinicia, vuelve a crashear.
    
    ```bash
    # 1. Ver los logs del intento ANTERIOR (el pod actual está reiniciando, puede estar vacío)
    kubectl logs my-scraper-pod-xxx --previous
    
    # 2. Ver los eventos
    kubectl describe pod my-scraper-pod-xxx
    # Buscá en Events: la causa del crash suele estar ahí
    
    # 3. Ver resource usage
    kubectl top pod my-scraper-pod-xxx
    # Si el pod muere por OOM (Out of Memory), el último evento lo dice
    
    # 4. Si los logs no alcanzan (el pod borra logs al crashear)
    # Cambiá el Dockerfile para logguear a un archivo montado como volume
    # O centralizá logs con Loki antes de debuggear
    ```
    
    ### 20.4 Debugging de OOM (Out of Memory)
    
    **Síntoma:** el pod se reinicia constantemente. `kubectl describe pod` muestra `OOMKilled`.
    
    ```yaml
    # Fix temporal: aumentar limits
    resources:
      requests:
        memory: "256Mi"
      limits:
        memory: "512Mi"       # ← aumentar a 1Gi
    ```
    
    **Causas comunes en scraping:**
    - Memory leak en el scraper (sesiones HTTP que no se cierran, objetos que no se liberan)
    - Playwright acumula páginas abiertas sin cerrar (cada `page = browser.new_page()` suma memoria)
    - El parser carga el HTML completo en memoria (si el HTML es muy grande, ej: 100MB+)
    
    **Fix estructural:**
    ```python
    # En Playwright: cerrar páginas después de usarlas
    def scrape_con_playwright(url):
        page = browser.new_page()
        try:
            page.goto(url)
            return page.content()
        finally:
            page.close()  # ¡Siempre!
    
    # En requests: usar Session y cerrarla
    with requests.Session() as session:
        # hacer requests
        pass  # la session se cierra sola al salir del with
    ```
    
    ### 20.5 Debugging de redes en K8s
    
    ```bash
    # ¿El pod puede resolver DNS?
    kubectl exec -it pod-name -- nslookup sql-server
    
    # ¿El pod puede conectarse a la DB?
    kubectl exec -it pod-name -- nc -zv sql-server 1433
    
    # ¿Hay NetworkPolicy bloqueando?
    kubectl get networkpolicy -n namespace
    
    # Probar conectividad desde un pod temporal
    kubectl run debug --image=nicolaka/netshoot -it --rm -- /bin/bash
    # Dentro del debug pod: curl http://service-name:8080/health
    ```
    
    ### 20.6 Debugging de Playwright en containers
    
    Playwright necesita dependencias del sistema que no están en imágenes mínimas.
    
    ```dockerfile
    # ❌ Así falla
    FROM python:3.11-slim
    RUN pip install playwright
    
    # ✅ Así funciona
    FROM mcr.microsoft.com/playwright:latest
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    ```
    
    **Problemas comunes:**
    - `Browser not found` → falta instalar browsers: `playwright install chromium`
    - `Missing shared libraries` → falta `libnss3`, `libnspr4`, etc. Usá la imagen oficial `mcr.microsoft.com/playwright`
    - `Fontconfig error` → falta `fonts-liberation`, `fonts-noto`
    - `Sandbox not available` → correr Chromium con `--no-sandbox` (solo en containers)
    
    ### 20.7 Debugging de Argo Workflows
    
    ```bash
    # Ver workflows
    argo list -n namespace
    
    # Logs de un paso específico
    argo logs workflow-name step-name -n namespace
    
    # Re-ejecutar un workflow
    argo resubmit workflow-name -n namespace
    
    # Ver estado detallado
    argo get workflow-name -n namespace
    ```
    
    **Errores comunes en Argo con scraping:**
    - **OOM en un paso:** el paso que parsea HTML se queda sin memoria. Resource limits muy bajos.
    - **Timeout en un paso:** la fuente tarda más de lo esperado. Aumentar `activeDeadlineSeconds`.
    - **Artifact no encontrado:** el paso anterior no produjo el artifact esperado. Revisar output.
    
    ### 20.8 El checklist cuando un container de scraper falla
    
    ```text
    1. kubectl describe pod → ¿Events muestra algo?
    2. kubectl logs --previous → ¿Hay error en el intento anterior?
    3. kubectl top pod → ¿OOM? ¿CPU alto?
    4. kubectl exec → ¿Puedo entrar al pod? ¿La app está viva?
    5. kubectl logs --tail=50 → ¿Qué dice el scraper?
    6. kubectl get events → ¿Hay eventos a nivel cluster?
    ```
    
    **Pro tip:** Si el pod crashea muy rápido y no alcanzás a ver los logs, agregá un `sleep(30)` al inicio del scraper para tener tiempo de ejecutar comandos.
    
    ```python
    # Solo para debugging — nunca en prod
    import time
    time.sleep(30)  # Te da tiempo para kubectl exec y revisar
    # ... resto del scraper
    ```
