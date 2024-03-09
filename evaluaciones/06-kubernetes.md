# 📝 Evaluación 6 — Kubernetes Fundamentos

> **Temas:** Pods, Deployments, Services, ConfigMaps, Secrets, Probes, Namespaces
> **Semana:** 6
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** Un `Deployment` en Kubernetes es ideal para aplicaciones stateless como scrapers.
V / F — Justificación:

**1.2** `livenessProbe` y `readinessProbe` tienen el mismo propósito: verificar que el contenedor está vivo.
V / F — Justificación:

**1.3** Un `Service` tipo ClusterIP solo es accesible desde dentro del cluster.
V / F — Justificación:

**1.4** Los `ConfigMap` y `Secret` pueden montarse como archivos dentro del Pod usando `volumeMounts`.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Qué pasa si un Pod en un Deployment falla (código de salida != 0)?

- a) Kubernetes no hace nada, el Pod queda en estado Error
- b) Kubernetes reinicia el Pod automáticamente según la política restartPolicy del controller
- c) Kubernetes elimina el Deployment
- d) Kubernetes envía una alerta pero no actúa

**2.2** ¿Cuál es la diferencia entre un `Service` ClusterIP y un `Service` NodePort?

- a) No hay diferencia
- b) ClusterIP expone el servicio internamente, NodePort también lo expone en un puerto del nodo
- c) NodePort es para bases de datos, ClusterIP para APIs
- d) ClusterIP es más rápido que NodePort

**2.3** ¿Para qué sirve `kubectl logs -f pod-name`?

- a) Ver el historial de reinicios de un Pod
- b) Hacer follow (streaming) de los logs de un Pod en tiempo real
- c) Ver el log de eventos del cluster
- d) Descargar los logs a un archivo local

**2.4** ¿Qué recurso de K8s usarías para tareas programadas (ej: scraper que corre cada hora)?

- a) Deployment
- b) CronJob
- c) DaemonSet
- d) StatefulSet

---

## 3. Escribir YAML (35 pts)

**3.1 (12 pts)** Escribí un `Deployment` para un scraper con:

- 3 réplicas
- Image: scraper:1.0
- Resource limits: 256Mi RAM, 0.5 CPU
- livenessProbe HTTP en /health puerto 8000

**3.2 (12 pts)** Escribí un `ConfigMap` con URLs de scraping y un `Secret` con credenciales de DB, y mostrá cómo se montan en el Deployment.

**3.3 (11 pts)** Escribí un `CronJob` que ejecute el scraper cada hora, con timeout de 30 minutos y 3 retries.

---

## 4. Pregunta conceptual (29 pts)

**"Explicá cómo un Senior debuggea un Pod que crashea al arrancar en K8s. Mencioná comandos específicos de kubectl (logs, describe, exec, events) y qué información busca en cada uno."**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** Deployment maneja réplicas stateless: cualquier Pod puede reemplazar a otro, no importa la identidad. Ideal para scrapers.
**1.2:** **Falso.** liveness = ¿está vivo? → si falla, reinicia. readiness = ¿está listo para recibir tráfico? → si falla, remueve del Service pero no reinicia.
**1.3:** **Verdadero.** ClusterIP es el tipo default. Solo accesible desde dentro del cluster. Para exponer externamente se necesita NodePort, LoadBalancer, o Ingress.
**1.4:** **Verdadero.** Ambos se montan como volúmenes o se inyectan como variables de entorno. Montados como archivos con permisos 0400 (Secret) es más seguro que env vars.

### 2. Multiple Choice

**2.1:** **b.** El Deployment controller tiene una política restartPolicy (Always, OnFailure, Never). Por defecto Always, que reinicia el Pod automáticamente.
**2.2:** **b.** ClusterIP: IP virtual interna. NodePort: ClusterIP + puerto en cada nodo del cluster (30000-32767). LoadBalancer: NodePort + balanceador de carga externo.
**2.3:** **b.** `kubectl logs -f pod-name` sigue los logs en vivo (streaming). Sin `-f` muestra los logs actuales y termina.
**2.4:** **b.** CronJob ejecuta Pods según un schedule cron. Para tareas batch recurrentes como scrapers diarios/horarios.

### 3. YAML

**3.1 Deployment:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scraper
  labels:
    app: scraper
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
      containers:
      - name: scraper
        image: scraper:1.0
        ports:
        - containerPort: 8000
        resources:
          limits:
            memory: "256Mi"
            cpu: "500m"
          requests:
            memory: "128Mi"
            cpu: "250m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 30
```

**3.2 ConfigMap + Secret:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scraper-config
data:
  urls: |-
    https://api.mercadolibre.com
    https://boletin.gob.ar
---
apiVersion: v1
kind: Secret
metadata:
  name: scraper-secrets
type: Opaque
stringData:
  db_password: "DbP@ss2026!"
---
# En el Deployment:
envFrom:
  - secretRef:
      name: scraper-secrets
volumeMounts:
  - name: config
    mountPath: /etc/config/urls
    subPath: urls
    readOnly: true
volumes:
  - name: config
    configMap:
      name: scraper-config
```

**3.3 CronJob:**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scraper-hourly
spec:
  schedule: "0 * * * *"
  jobTemplate:
    spec:
      backoffLimit: 3
      activeDeadlineSeconds: 1800
      template:
        spec:
          containers:
          - name: scraper
            image: scraper:1.0
          restartPolicy: OnFailure
```

### 4. Debugging

```bash
# 1. kubectl describe pod <pod> 
#    → Events, container status, reason (ImagePullBackOff, CrashLoopBackOff, etc.)

# 2. kubectl logs <pod>
#    → Últimos logs antes del crash. Útil si el container logueó algo.

# 3. kubectl logs <pod> --previous
#    → Logs de la ejecución ANTERIOR (si el container se reinició)

# 4. kubectl get events --sort-by='.lastTimestamp'
#    → Eventos del cluster filtrados por tiempo

# 5. kubectl exec -it <pod> -- sh
#    → Shell dentro del container (si está running, no crashloop)

# 6. kubectl get pod -o yaml | grep -A 5 lastState
#    → Último estado antes del crash (exit code, reason, message)
```

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. YAML | 35 | /35 |
| 4. Conceptual | 29 | /29 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: Explain the relationship between Pods, Deployments, and Services in Kubernetes. What is a CronJob and when would you use it for scraping? How do ConfigMaps and Secrets work?
