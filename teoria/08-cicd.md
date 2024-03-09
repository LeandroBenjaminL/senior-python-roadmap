# 🚀 CI/CD — Continuous Integration / Continuous Deployment

> CI/CD no es "tener un pipeline". Es diseñar un sistema donde cada cambio en el código
> pasa por lint → test → build → deploy automáticamente, con gates de calidad en cada paso.
>
> **Peso en entrevista:** 🟢 Medio-bajo. No te van a entrevistar sobre CI/CD,
> pero si mencionás "layer caching" o "matrices" en la pregunta de performance, suma.
>
> Se complementa con `teoria/07-testing-avanzado.md` (tests) y `teoria/03-docker-k8s-argo.md` (deploy).

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Conceptos base | CI vs CD, pipeline multi-etapa |
| 2 | GitHub Actions | Workflows, jobs, steps, matrices |
| 3 | Docker en CI | Layer caching, multi-stage, push a registry |
| 4 | PR checks | Lint, type check, tests, coverage gate |
| 5 | Deploy a K8s | kubectl, helm upgrade, rollback |
| 6 | Estrategias de branching | Git Flow, GitHub Flow, trunk-based |
| 7 | Estrategias de deploy | Rolling, Blue/Green, Canary |
| 8 | En la entrevista | Lo que suma puntos |

---

## 1. 🏗️ Conceptos base

📖 **In English:** CI/CD automates building, testing, and deploying code. Continuous Integration runs tests on every push. Continuous Delivery deploys to staging automatically. Continuous Deployment goes to production.


### 1.1 CI vs CD

| | Continuous Integration | Continuous Delivery/Deployment |
| :-- | :---------------------- | :------------------------------- |
| **Qué hace** | Cada push → compila, lint, test | Cada push que pasa CI → deploya |
| **Gates** | Tests pasan, coverage mínimo, lint ok | CI pasa + aprobación (CD) o automático (CD) |
| **Herramientas** | GitHub Actions, GitLab CI, Jenkins | Argo CD, Spinnaker, GitHub Actions |
| **Para qué** | Detectar errores temprano | Lanzar rápido y seguro |

### 1.2 Pipeline multi-etapa

```text
┌─────────┐   ┌────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Lint   │ → │  Type  │ → │   Test   │ → │  Build   │ → │  Deploy  │
│ (ruff)  │   │ (mypy) │   │ (pytest) │   │ (Docker) │   │ (K8s)    │
└─────────┘   └────────┘   └──────────┘   └──────────┘   └──────────┘
     │             │             │              │              │
     ▼             ▼             ▼              ▼              ▼
  fallo?        fallo?        fallo?          fallo?         fallo?
  abortar       abortar       abortar         abortar        rollback
```

**Principio:** abortar rápido. Si lint falla en 2 segundos, no esperés 5 minutos a que termine el build.

---

## 2. ⚙️ GitHub Actions

📖 **In English:** GitHub Actions defines workflows in YAML. Workflows have triggers (push, PR, schedule), jobs (run on runners), and steps (actions or commands). Reusable workflows reduce duplication.


### 2.1 Estructura básica

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install ruff
      - run: ruff check src/

  test:
    needs: lint                  # no correr si lint falló
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pip install pytest pytest-cov
      - run: pytest --cov=src --cov-fail-under=80
```

### 2.2 Jobs en paralelo con matrices

```yaml
jobs:
  test-matrix:
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -r requirements.txt
      - run: pytest
```

### 2.3 Caching de dependencias

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"        # ← cachea ~/.cache/pip automáticamente
```

### 2.4 Caching de Docker layers

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Cache Docker layers
  uses: actions/cache@v4
  with:
    path: /tmp/.buildx-cache
    key: ${{ runner.os }}-buildx-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-buildx-

- name: Build and push
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: ghcr.io/${{ github.repository }}:latest
    cache-from: type=local,src=/tmp/.buildx-cache
    cache-to: type=local,dest=/tmp/.buildx-cache-new
```

### 2.5 Pipeline completo lint → test → build → deploy

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: "pip" }
      - run: pip install ruff mypy
      - run: ruff check src/
      - run: mypy src/

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: "pip" }
      - run: pip install -r requirements.txt
      - run: pip install pytest pytest-cov
      - run: pytest --cov=src --cov-fail-under=80 -v

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - name: Log in to registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }},${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to K8s
        run: |
          kubectl set image deployment/scraper-api \
            scraper-api=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            --record
        env:
          KUBECONFIG: ${{ secrets.KUBECONFIG }}
```

```mermaid
graph LR
subgraph Push / PR
CODE[git push] --> GH[GitHub]
end

subgraph CI - GitHub Actions
GH --> BUILD[Build & Test]
BUILD --> LINT[Lint / Type Check]
LINT --> UNIT[pytest unit]
UNIT --> INTEGRATION[Testcontainers
integración SQL Server]
INTEGRATION --> DOCKER_BUILD[Docker build
multi-stage]
end

subgraph CD
DOCKER_BUILD --> PUSH[Docker Push
ghcr.io/miscanner]
PUSH --> DEPLOY[Deploy a K8s
kubectl set image]
end

subgraph Verify
DEPLOY --> HEALTH[Health check
/readyz]
HEALTH --> SLACK[Notificar Slack]
end

style CODE fill:#4A90D9,color:#fff
style DOCKER_BUILD fill:#E8A838,color:#fff
style DEPLOY fill:#50B86C,color:#fff
style HEALTH fill:#50B86C,color:#fff
```

---

## 3. 🐳 Docker en CI

📖 **In English:** Build Docker images in CI with Docker layer caching for speed. Use docker/build-push-action to build multi-architecture images and push to a container registry like Docker Hub or GHCR.


### 3.1 Reglas de oro

1. **Cacheá las capas de Docker** (buildx cache). Sin cache, cada build descarga pip desde cero.
2. **Usá tags semánticos** (`v1.2.3`, `latest`, `git-sha`). No solo `latest` — no podés hacer rollback.
3. **Multi-stage build** en CI. La imagen final va a producción, no la imagen de builder.
4. **Escaneá vulnerabilidades** con `docker scout quick <image>`.

### 3.2 Tagging strategy

```yaml
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    tags: |
      ghcr.io/org/scraper:latest
      ghcr.io/org/scraper:${{ github.sha }}
      ghcr.io/org/scraper:${{ github.ref_name }}
```

**Por qué:** `latest` es el default, `git-sha` permite rollback preciso, `branch-name` sirve para debuggear.

---

## 4. ✅ PR checks

📖 **In English:** PR checks enforce quality gates: linting, type checking, unit tests, integration tests, and build verification. Failing checks block merging. Required reviews add human oversight.


### 4.1 Gates obligatorios

| Gate | Herramienta | Tiempo | Por qué |
| :----- | :------------ | :------: | :-------- |
| Lint | ruff | < 1s | Errores de estilo, imports no usados |
| Type check | mypy | < 5s | Errores de tipo que serían bugs en runtime |
| Test | pytest | < 2min | Tests unitarios + integración |
| Coverage | pytest-cov | (incluido) | Asegurar que los tests cubren el código nuevo |
| Build | Docker | < 3min | Asegurar que la imagen buildéa |

### 4.2 Configuración en GitHub

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks
on:
  pull_request:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: "pip" }
      - run: pip install ruff mypy pytest pytest-cov
      - run: ruff check src/
      - run: mypy src/
      - run: pytest --cov=src --cov-fail-under=80
```

En GitHub Settings → Branches, marcá "Require status checks to pass before merging" y seleccioná este workflow.

---

## 5. 🚢 Deploy a K8s

📖 **In English:** Deploy to Kubernetes by updating the Deployment image tag. Use kubectl set image or Helm upgrade. GitOps tools like Argo CD sync the cluster state with the Git repository automatically.


### 5.1 kubectl set image (simple)

Para deploys rápidos donde solo cambia la imagen:

```yaml
- name: Deploy
  run: |
    kubectl set image deployment/scraper-api \
      scraper-api=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
    kubectl rollout status deployment/scraper-api
```

### 5.2 Helm upgrade (completo)

Cuando los cambios incluyen config, secrets, o recursos adicionales:

```yaml
- name: Deploy with Helm
  run: |
    helm upgrade --install scraper-api ./charts/scraper-api \
      --namespace scrapers \
      --set image.tag=${{ github.sha }} \
      --set image.repository=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }} \
      --wait --timeout 5m
```

### 5.3 Rollback automático

```yaml
- name: Deploy
  run: |
    kubectl set image deployment/scraper-api scraper-api=$IMAGE
    kubectl rollout status deployment/scraper-api --timeout=5m || \
      (kubectl rollout undo deployment/scraper-api && exit 1)
```

Si el rollout no termina en 5 minutos (pods Crashing, probes fallando), revierte automáticamente.

### 5.4 GitOps con Argo CD

Con Argo CD, el pipeline solo buildéa la imagen y la pushea al registry. **Argo CD detecta el cambio y deploya automáticamente.**

```yaml
# CI solo build → push
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/org/scraper:${{ github.sha }}
```

```yaml
# En el repo de infra, un update automático del tag
# Argo CD lo detecta y sincroniza
# (o usás Image Updater de Argo CD)
```

---

## 6. 🌿 Estrategias de branching

📖 **In English:** Common branching strategies: GitHub Flow (feature branches → main), Git Flow (develop, release branches), and trunk-based (short-lived branches, frequent merges to main).


| Estrategia | Cómo funciona | Para quién |
| :----------- | :-------------- | :----------- |
| **GitHub Flow** | main → feature branch → PR → merge | Equipos chicos, CI/CD frecuente ⭐ |
| **Git Flow** | main + develop + feature + release + hotfix | Equipos grandes, releases programados |
| **Trunk-based** | main + feature branches cortas (días) | Deploy continuo, feature flags |

**Para tu caso** (scraper con migración a K8s/Argo):

```text
main  ──●────────────●────────────────●──
         \          / \              /
features  ●──●──●─●   ●──●──●──●──●
                  PR              PR
```

**Regla simple:** feature branch → PR → CI pasa → merge a main → deploy automático.

---

## 7. 🔄 Estrategias de deploy

📖 **In English:** Deployment strategies: rolling update (zero-downtime, gradual), blue/green (full switch between environments), canary (gradual traffic shift), and recreate (kill all, start new — has downtime).


### 7.1 Rolling update (default K8s)

Reemplaza pods de a uno. Sin downtime.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1      # máximo pods caídos a la vez
    maxSurge: 1            # máximo pods extra temporales
```

### 7.2 Blue/Green

Dos entornos idénticos. El nuevo (green) se deploya junto al viejo (blue). Cuando green está listo, se cambia el tráfico.

```yaml
# 1. Deploy versión green
kubectl apply -f deployment-green.yaml

# 2. Esperar a que esté ready
kubectl rollout status deployment/scraper-api-green

# 3. Cambiar service a green
kubectl patch service scraper-api -p '{"spec":{"selector":{"version":"green"}}}'

# 4. Si falla, volver a blue
kubectl patch service scraper-api -p '{"spec":{"selector":{"version":"blue"}}}'
```

### 7.3 Canary

Un % pequeño del tráfico va a la nueva versión. Si no hay errores, se aumenta gradualmente.

```yaml
# Deploy canary con 1 réplica (vs 9 de la versión actual → 10% del tráfico)
kubectl scale deployment/scraper-api-canary --replicas=1
kubectl scale deployment/scraper-api-stable --replicas=9

# Service distribuye el tráfico entre ambas (mismo selector, diferente weight con Service Mesh o Istio)
```

---

## 8. 🎯 En la entrevista

📖 **In English:** For the interview: explain your CI/CD pipeline design, how you handle failed deployments, the difference between blue/green and canary deploys, and when to use each branching strategy.


| Decí esto... | Muestra que... |
| :------------- | :--------------- |
| _"El pipeline aborta rápido: lint falla en 1s, no esperás 3min de build."_ | Diseñaste pipelines eficientes |
| _"Uso cache de Docker layers en CI — build en 1 min en vez de 5."_ | Optimizaste CI real |
| _"Rollback automático si el rollout status no termina en 5 minutos."_ | Pensaste en recoverabilidad |
| _"GitHub Actions matrix test: Python 3.11 y 3.12 en Linux y Windows."_ | Testeás en multi-plataforma |
| _"Deploy con Helm + Argo CD: el CD escucha el registry y deploya solo."_ | Entendés GitOps |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
| :--------- | :----------------- |
| ¿Cómo acelerarías un pipeline lento? | 1. Cache de dependencias (pip, Docker layers). 2. Multi-stage para build lento. 3. Matriz para paralelizar tests. 4. Abortar rápido: lint antes que tests. |
| ¿Cómo harías rollback de un deploy fallido? | `kubectl rollout undo`, o Helm rollback, o Argo CD sync a versión anterior. Siempre con tags semánticos (git-sha), no solo `latest`. |
| ¿Cómo evitás que código roto llegue a producción? | PR checks obligatorios: ruff + mypy + pytest + coverage + build. Y después, canary deploy o rolling update con health checks. |

---

> **Resumen:** CI no es "tener un pipeline". Es tener gates de calidad que atrapan errores antes de producción. CD no es "deployar automáticamente". Es poder deployar rápido y, si algo sale mal, volver atrás en segundos. La combinación CI/CD + K8s + Argo CD es el gold standard moderno.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| pipeline | tubería / flujo | CI/CD pipeline |
| build | compilar / construir | Docker image build |
| release | lanzamiento | software release version |
| deployment | despliegue | deploy to production |
| rollback | retroceder | rollback to previous version |
| artifact | artefacto | build artifact (binary, image) |
| trigger | disparador | pipeline trigger (push, PR) |
| stage | etapa | pipeline stage (test, build, deploy) |
