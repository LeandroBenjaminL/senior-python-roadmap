# 🏋️ Ejercicio 09 — Deployar Scraper en Kubernetes

> **Nivel 2 | Semana 6**
> **Temas:** Pods, Deployments, Services, ConfigMaps, Secrets, Probes, CronJobs
> **Teoría relacionada:** `teoria/03-docker-k8s-argo.md` (secciones 5-12)

---

## 🎯 Objetivo


📖 **In English:** Create Kubernetes manifests (Deployment, Service, ConfigMap, Secret) for a scraper. Configure resource limits, health probes, and rolling updates.

Deployar el scraper dockerizado (ejercicio 07) en un clúster local de Kubernetes (minikube/k3d) con ConfigMaps, Secrets, Probes, y un CronJob scheduleado.

## 📝 Consigna

### 1. ConfigMaps y Secrets

Creá los manifiestos:

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scraper-config
data:
  SOURCE_URL: "https://boletinoficial.gob.ar"
  TIMEOUT_SECONDS: "30"
  MAX_RETRIES: "3"
  LOG_LEVEL: "INFO"
```

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
stringData:
  DB_USER: sa
  DB_PASSWORD: "Str0ngP@ssw0rd!"
  DB_CONNECTION: "DRIVER={ODBC Driver 18 for SQL Server};SERVER=sqlserver;DATABASE=scraping;UID=sa;PWD=Str0ngP@ssw0rd!"
```

### 2. Deployment con Probes

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scraper-api
spec:
  replicas: 2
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
          envFrom:
            - configMapRef:
                name: scraper-config
            - secretRef:
                name: db-credentials
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

### 3. Service

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: scraper-api
spec:
  selector:
    app: scraper-api
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
```

### 4. CronJob

```yaml
# cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scraper-boletin
spec:
  schedule: "0 8 * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: scraper
              image: scraper:latest
              envFrom:
                - configMapRef:
                    name: scraper-config
                - secretRef:
                    name: db-credentials
          restartPolicy: Never
```

### 5. Verificación

```bash
# 1. Aplicar manifiestos
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f cronjob.yaml

# 2. Verificar
kubectl get pods
kubectl get svc scraper-api
kubectl logs deployment/scraper-api

# 3. Simular fallo
kubectl delete pod scraper-api-xxx    # debe recrearse automáticamente

# 4. Ver CronJob
kubectl get cronjobs
kubectl get jobs
```

## ✅ Criterios de aceptación

- [ ] `kubectl get pods` muestra 2/2 replicas Running y Ready
- [ ] `kubectl describe pod` muestra Liveness/Readiness probes configuradas
- [ ] Si matás un pod, se recrea automáticamente en < 30s
- [ ] El CronJob aparece en `kubectl get cronjobs`
- [ ] Los logs del scraper llegan a `kubectl logs`

## 💡 Ayuda

- `kubectl describe pod scraper-api-xxx` muestra eventos útiles (ImagePull, Probe fail, etc.)
- Si la imagen no se encuentra: `kubectl describe pod` muestra `ErrImagePull`
- `kubectl port-forward svc/scraper-api 8000:8000` expone el service localmente
- Para probar probes: sacale el endpoint /health temporalmente y el pod debería reiniciarse

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

