# 📝 Evaluación 9 — Argo Workflows

> **Temas:** DAGs, withParam, Artifacts, Script Templates, CronWorkflows, retry strategies
> **Semana:** 9
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En Argo Workflows, un DAG template permite ejecutar pasos en paralelo si no tienen dependencias entre sí.
V / F — Justificación:

**1.2** `withParam` permite generar dinámicamente contenedores basados en el output JSON de un paso anterior.
V / F — Justificación:

**1.3** Los Artifacts en Argo permiten pasar archivos entre pasos, por ejemplo: el paso A guarda raw HTML, el paso B lo lee y parsea.
V / F — Justificación:

**1.4** Un CronWorkflow en Argo es lo mismo que un CronJob de Kubernetes.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la diferencia entre un template tipo `steps` y uno tipo `dag`?

- a) No hay diferencia, son sinónimos
- b) Steps ejecuta secuencialmente con paralelismo manual; DAG define dependencias automáticas
- c) DAG es más rápido que Steps
- d) Steps solo funciona con containers pequeños

**2.2** ¿Para qué sirve un `script` template en Argo?

- a) Para definir variables de scripting dentro del workflow
- b) Para ejecutar código inline (Python, bash) sin necesidad de un container externo
- c) Para escribir scripts de prueba
- d) Para documentar el workflow

**2.3** Si en un DAG template el paso B depende de A, y el paso C depende de A, ¿cómo se ejecuta?

- a) A → B → C (secuencial)
- b) A → (B y C en paralelo) tan pronto como A termina
- c) A → B, después de B → C
- d) B y C en paralelo, después A

**2.4** En Argo, `retryStrategy` con `backoff` permite:

- a) Reintentar pasos fallidos con tiempo de espera creciente entre intentos
- b) Reintentar todo el workflow desde el principio
- c) Aumentar recursos en cada reintento
- d) Reintentar solo en días hábiles

---

## 3. Escribir YAML (35 pts)

**3.1 (15 pts)** Escribí un Argo Workflow que:

- Paso A (script): descubre URLs de una fuente y genera JSON con las URLs
- Paso B, C, D (paralelo): scrapea cada URL del output del paso A (usar withParam)
- Paso E (script): consolida los resultados
- Límite de paralelismo: 5

**3.2 (10 pts)** Escribí un CronWorkflow que ejecute el scraper cada hora, con concurrency policy "Replace" (si el anterior no terminó, lo reemplaza).

**3.3 (10 pts)** Agregá retryStrategy al workflow con: backoff, 3 reintentos, política "Always".

---

## 4. Pregunta conceptual (29 pts)

**"Explicá cómo usarías Argo Workflows para orquestar un scraper de 500 fuentes que se ejecuta diariamente. Incluí: descubrimiento de URLs, scraping paralelo, consolidación, y manejo de fallos. ¿Qué ventaja tiene Argo sobre un script Python con asyncio?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** DAG template define dependencias con `dependencies: [paso]`. Pasos sin dependencias entre sí se ejecutan en paralelo automáticamente.
**1.2:** **Verdadero.** `withParam` itera sobre un array JSON del output de un paso anterior. Es la feature más poderosa de Argo para fan-out dinámico.
**1.3:** **Verdadero.** Artifacts permiten pasar archivos entre steps. Se necesita un artifact repository (S3/MinIO). Útil para pasar raw HTML, CSV, JSON entre pasos.
**1.4:** **Falso.** CronWorkflow de Argo es un CRD que Argo maneja. Tiene más features que CronJob de K8s (suspender, concurrency policy, workflow metadata).

### 2. Multiple Choice

**2.1:** **b.** Steps corre secuencialmente (salvo que uses `parallelism`). DAG define dependencias y resuelve automáticamente el orden de ejecución en paralelo.
**2.2:** **b.** Script template ejecuta código inline (Python, bash) sin necesidad de container. Útil para pasos ligeros (transformar datos, validar, consolidar).
**2.3:** **b.** A se ejecuta primero. Cuando A termina, B y C arrancan en paralelo porque ambos dependen solo de A (no entre sí).
**2.4:** **a.** `retryStrategy` con `backoff` reintenta el paso con delay creciente (ej: 1s, 2s, 4s). Se puede configurar cuántos reintentos y qué errores reintentar.

### 3. YAML

**3.1 Workflow con DAG + withParam:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: scraper-
spec:
  entrypoint: scraping-pipeline
  parallelism: 5
  templates:
  - name: scraping-pipeline
    dag:
      tasks:
      - name: discover-urls
        template: discover
      - name: scrape-urls
        template: scrape
        depends: "discover-urls"
        withParam: "{{tasks.discover-urls.outputs.parameters.urls}}"
      - name: consolidate
        template: consolidate
        depends: "scrape-urls"

  - name: discover
    script:
      image: python:3.12-slim
      command: [python]
      source: |
        import json
        urls = ["https://src1.com", "https://src2.com", "https://src3.com"]
        print(json.dumps(urls))

  - name: scrape
    script:
      image: python:3.12-slim
      command: [python]
      source: |
        import requests, sys
        url = "{{inputs.parameters.url}}"
        resp = requests.get(url)
        print(resp.text)

  - name: consolidate
    script:
      image: python:3.12-slim
      command: [python]
      source: |
        print("Consolidando resultados...")
```

**3.2 CronWorkflow:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: scraper-hourly
spec:
  schedule: "0 * * * *"
  concurrencyPolicy: "Replace"
  workflowSpec:
    entrypoint: scraping-pipeline
    # ... templates
```

**3.3 RetryStrategy:**

```yaml
- name: scrape
  retryStrategy:
    limit: 3
    retryPolicy: "Always"
    backoff:
      duration: "2"
      factor: 2
      maxDuration: "30"
  script:
    ...
```

### 4. Conceptual

**Argo vs asyncio:**

- **Argo:** Orquestación declarativa (YAML), persistente, monitoreable via UI, maneja fallos y retries automáticamente, DAG visualization, artifacts, parametrización.
- **asyncio:** Programático, más flexible, menos overhead, pero sin UI, sin persistencia de estado, sin manejo automático de fallos, sin artifacts.

**Para 500 fuentes:** Argo permite descubrimiento dinámico (un paso descubre URLs, los siguientes se instancian por URL con withParam). Cada URL es un container independiente (aislamiento). Si una falla, solo esa falla. La UI de Argo muestra el DAG completo con el estado de cada paso. asyncio sería más eficiente en recursos pero menos observable y manejable.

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

Answer in English: What is a DAG and how does Argo Workflows implement it? Explain withParam vs withItems for dynamic fan-out. How do Artifacts work in Argo workflows?
