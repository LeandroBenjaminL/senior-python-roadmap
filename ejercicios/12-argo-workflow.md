# 🏋️ Ejercicio 12 — Argo Workflows: DAG con Scraping Paralelo Dinámico

> **Nivel 3 | Semana 9**
> **Temas:** Argo DAG, withParam, Artifacts, CronWorkflow, parallelism
> **Teoría relacionada:** `teoria/03-docker-k8s-argo.md` (secciones 13-17)

---

## 🎯 Objetivo


📖 **In English:** Create an Argo Workflow DAG that scrapes multiple sources in parallel, validates data, loads into SQL Server, and sends a notification.

Crear un Argo Workflow que: descubra URLs dinámicamente → lance scrapers en paralelo con `withParam` → consolide resultados → inserte en DB. Todo corriendo en un clúster K8s local.

## 📝 Consigna

### 1. Instalar Argo Workflows

```bash
# En el clúster (minikube/k3d)
kubectl create namespace argo
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/latest/download/install.yaml

# Verificar
kubectl -n argo get pods

# Port-forward para UI
kubectl -n argo port-forward deployment/argo-server 2746:2746

# UI: https://localhost:2746
```

### 2. Workflow: discover → scrape paralelo → consolidate → load

Creá `scraper-workflow.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: scraper-flow-
spec:
  entrypoint: main
  parallelism: 5

  templates:
    # === PASO 1: Discover URLs ===
    - name: discover-links
      script:
        image: python:3.12-slim
        command: [python]
        source: |
          import json
          # Simular descubrimiento de URLs de categorías
          urls = [
            {"url": "https://ejemplo.com/cat/1", "categoria": "electronica"},
            {"url": "https://ejemplo.com/cat/2", "categoria": "hogar"},
            {"url": "https://ejemplo.com/cat/3", "categoria": "deportes"},
            {"url": "https://ejemplo.com/cat/4", "categoria": "juguetes"},
            {"url": "https://ejemplo.com/cat/5", "categoria": "libros"},
          ]
          print(json.dumps(urls))

    # === PASO 2: Scraper Worker (uno por URL) ===
    - name: scraper-worker
      inputs:
        parameters:
          - name: url
          - name: categoria
      container:
        image: python:3.12-slim
        command: [python, -c]
        args:
          - |
            import requests, json, sys
            url = "{{inputs.parameters.url}}"
            categoria = "{{inputs.parameters.categoria}}"
            # Simular scraping
            data = {"categoria": categoria, "items": 10, "status": "ok"}
            print(json.dumps(data))
      outputs:
        artifacts:
          - name: result
            path: /tmp/result.json
            archive:
              none: {}

    # === PASO 3: Consolidar resultados ===
    - name: consolidate
      inputs:
        artifacts:
          - name: results
            path: /tmp/results
            archive:
              none: {}
      script:
        image: python:3.12-slim
        command: [python]
        source: |
          import json, os
          total = []
          for f in os.listdir("/tmp/results"):
              with open(f"/tmp/results/{f}") as fp:
                  total.append(json.load(fp))
          print(json.dumps({"total_items": sum(r["items"] for r in total), "categorias": len(total)}))

    # === DAG PRINCIPAL ===
    - name: main
      dag:
        tasks:
          - name: discover
            template: discover-links

          - name: scrape-all
            depends: discover
            template: scraper-worker
            arguments:
              parameters:
                - name: url
                  value: "{{item.url}}"
                - name: categoria
                  value: "{{item.categoria}}"
            withParam: "{{tasks.discover.outputs.result}}"
            parallelism: 3

          - name: consolidate
            depends: scrape-all
            template: consolidate
```

### 3. CronWorkflow

Creá `cron-scraper.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: scraper-diario
spec:
  schedule: "0 8 * * *"
  timezone: "America/Argentina/Buenos_Aires"
  concurrencyPolicy: "Forbid"
  startingDeadlineSeconds: 600
  workflowSpec:
    entrypoint: main
    # ... mismo template de arriba ...
```

### 4. Verificación

```bash
# Correr el workflow
argo submit scraper-workflow.yaml -n argo --watch

# Ver en UI
# https://localhost:2746

# Ver logs de un paso específico
argo logs @latest -n argo --step consolidate

# Ver el DAG
argo get @latest -n argo

# Listar workflows
argo list -n argo
```

## ✅ Criterios de aceptación

- [ ] `argo submit scraper-workflow.yaml` corre y termina exitosamente
- [ ] La UI muestra el DAG con discover → scrape-all (N pasos) → consolidate
- [ ] El paso discover genera el array JSON y `withParam` instancia un contenedor por URL
- [ ] `parallelism: 3` limita los scrapers concurrentes
- [ ] El paso consolidate recibe los artifacts de todos los scrapers
- [ ] CronWorkflow aparece en `argo list` como cron workflow

## 💡 Ayuda

- Necesitás configurar un artifact repository (MinIO/S3) para pasar datos entre pasos. Para desarrollo, podés usar el artifact repository por defecto (emptyDir)
- Si no configuraste artifact repository, usá `archive: { none: {} }` para evitar errores
- `argo logs @latest` muestra los logs del último workflow
- Para debuggear un paso: `argo logs @latest --step scrape-all -n argo`
- La UI muestra en tiempo real el estado del DAG

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

