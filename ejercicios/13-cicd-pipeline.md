# 🏋️ Ejercicio 13 — GitHub Actions: CI/CD Pipeline Completo

> **Nivel 3 | Semana 11**
> **Temas:** GitHub Actions, Docker layer caching, Testcontainers, deploy a K8s, PR checks
> **Teoría relacionada:** `teoria/08-cicd.md`, `teoria/07-testing-avanzado.md`

---

## 🎯 Objetivo


📖 **In English:** Design a GitHub Actions CI/CD pipeline: lint, test (unit + integration), build Docker image, push registry, deploy to Kubernetes.

Crear un pipeline CI/CD completo en GitHub Actions que: lint → test (con Testcontainers) → build (con layer caching) → push a registry → deploy a K8s.

## 📝 Consigna

### 1. Crear el workflow

Creá `.github/workflows/ci-cd.yml` en tu repo:

```yaml
name: CI/CD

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
    name: Lint + Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"
      - run: pip install ruff mypy
      - run: ruff check src/
      - run: mypy src/ --strict

  test:
    name: Tests (unit + integration)
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"
      - run: pip install -r requirements.txt
      - run: pip install pytest pytest-cov pytest-asyncio
      - name: Run tests
        run: pytest --cov=src --cov-fail-under=80 -v
        env:
          # Variables para Testcontainers (SQL Server)
          SA_PASSWORD: "Test1234!"
          DB_CONNECTION: "test"

  build:
    name: Build Docker image
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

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
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    name: Deploy to K8s
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Configure kubectl
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > $HOME/.kube/config

      - name: Deploy
        run: |
          kubectl set image deployment/scraper-api \
            scraper-api=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
            --record || echo "Deployment no encontrado, ejecutando helm..."

      - name: Rollback on failure
        if: failure()
        run: |
          kubectl rollout undo deployment/scraper-api || true
          echo "Rollback ejecutado"
```

### 2. Configurar secrets en GitHub

| Secret | Valor |
|:-------|:------|
| `KUBECONFIG` | Archivo kubeconfig en base64 para acceder al clúster |

```bash
# Generar KUBECONFIG
cat ~/.kube/config | base64 -w0
```

### 3. Test Matrix (opcional)

Agregá una matrix para testear múltiples versiones de Python:

```yaml
test:
  strategy:
    matrix:
      python-version: ["3.11", "3.12"]
  steps:
    - uses: actions/setup-python@v5
      with:
        python-version: ${{ matrix.python-version }}
```

### 4. Verificación

- Hacé un push a main → debe ejecutar el pipeline completo
- Hacé un PR → debe ejecutar solo lint + test (no build ni deploy)
- Rompé un test intencionalmente → el pipeline debe fallar en test, no en build
- Verificá que el Docker cache acelera el segundo build

## ✅ Criterios de aceptación

- [ ] `lint` corre ruff + mypy en < 30s
- [ ] `test` corre todos los tests (incluyendo Testcontainers con SQL Server)
- [ ] `build` produce la imagen Docker con layer caching
- [ ] `deploy` actualiza el deployment en K8s
- [ ] El PR check bloquea merge si los tests fallan
- [ ] Rollback automático si el deploy falla
- [ ] La matrix de Python corre tests en 3.11 y 3.12

## 💡 Ayuda

- Para Testcontainers en GitHub Actions, Docker está disponible por defecto en runners ubuntu-latest
- `cache-from: type=gha` usa GitHub Actions cache para Docker layers (mucho más rápido)
- El secret `KUBECONFIG` debe ser el archivo kubeconfig en base64
- `.github/workflows/ci-cd.yml` es la ruta estándar para GitHub Actions
- Probá primero con `on: [push]` para desarrollo, después limitá a `on: push: branches: [main]`

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

