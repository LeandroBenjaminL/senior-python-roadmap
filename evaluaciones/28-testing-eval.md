# 🧪 Evaluación: Testing Strategy — Decidir qué y cómo testear

> **Tipo:** Testing & Quality Strategy
> **Duración estimada:** 35-45 minutos
> **Evalúa:** Capacidad de diseñar una estrategia de testing para un sistema real, priorizando esfuerzo vs cobertura
> **Modalidad:** 2 escenarios + 1 diseño de estrategia

---

## 📋 Instrucciones

El testing no es "escribir tests". Es **decidir qué vale la pena testear, cómo, y cuánto**. Un Senior sabe cuándo un test unitario es la herramienta correcta y cuándo es pérdida de tiempo.

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Priorización | 25% | Identifica qué testear PRIMERO (no intenta testear todo) |
| Selección de tipo de test | 25% | Elige el tipo correcto para cada caso (unit, integration, e2e) |
| Análisis de riesgo | 20% | Identifica qué partes del sistema son más críticas y frágiles |
| Trade-offs | 20% | Reconoce que 100% coverage es una trampa, no una meta |
| Testability | 10% | Propone cambios en el diseño para hacerlo más testeable |

---

## 📝 Escenario 1: El scraper sin tests

### Contexto

Llegás a un scraper que funciona hace 2 años. Nunca tuvo tests. Tiene 15,000 líneas de Python, sin documentación. El equipo quiere empezar a testear pero no sabe por dónde arrancar.

```text
Estructura del proyecto:
scraper/
├── main.py           # Entry point, 500 líneas
├── scheduler.py      # Planifica scrapeos
├── downloader.py     # HTTP client, 2000 líneas
├── parser/           # Parsers por fuente
│   ├── base.py
│   ├── fuente_a.py   # 1500 líneas
│   └── fuente_b.py   # 1200 líneas
├── db/               # Capa de datos
│   ├── models.py
│   └── repository.py
├── api/              # API REST
│   ├── routes.py
│   └── auth.py
└── utils.py          # Helpers varios

Historial de bugs (últimos 6 meses):
- 8 bugs en downloader (timeouts mal manejados, retry logic rota)
- 5 bugs en parser/fuente_a (cambios estructurales no detectados)
- 3 bugs en api/routes (parámetros incorrectos)
- 1 bug en db/repository (MERGE mal formado)
```

### Tu tarea

1. ¿Por dónde empezás a testear? ¿En qué orden?
2. ¿Qué tipo de tests para cada módulo? (unit, integration, e2e)
3. ¿Cuánto coverage buscás en 3 meses vs en 12 meses?
4. ¿Qué cambios de diseño harías para mejorar testability?

<details>
<summary>🔍 Resolución posible</summary>

### 1. Prioridad por riesgo

| Orden | Módulo | Por qué primero | Tipo de test |
| :-----: | :------- | :---------------- | :------------- |
| 1 | **downloader.py** | 8 bugs en 6 meses. Es la interfaz con el mundo externo — si falla acá, no hay datos | Integration test (mock HTTP) |
| 2 | **parser/fuente_a.py** | 5 bugs. Cambios estructurales rompen el parser más usado | Characterization test (con datos reales guardados) |
| 3 | **db/repository.py** | Solo 1 bug pero es el más peligroso (datos corruptos en DB) | Integration test (con SQL Server real o testcontainers) |
| 4 | **api/routes.py** | Tests de API son fáciles de escribir y dan confianza rápida | Integration test (httpx + FastAPI TestClient) |
| 5 | **scheduler.py** | Baja tasa de bugs. Tiene lógica compleja pero estable | Unit test con mocks |
| 6 | **utils.py** | Helpers — test unitarios rápidos si tienen lógica no trivial | Unit test |

### 2. Tipos de test por módulo

```text
downloader.py:
  ✅ Integration: mockear HTTP (responses library), probar timeouts, retries, 429s
  ❌ Unit: aislar downloader sin HTTP no prueba lo que importa

parser/fuente_a.py:
  ✅ Characterization: guardar 20 respuestas reales de la fuente, congelar como fixtures
  ✅ Snapshot testing: si el output cambia, el test falla y alguien revisa
  ❌ Unit con mocks: frágil, se rompe cuando la fuente cambia (que es justo lo que queremos detectar)

db/repository.py:
  ✅ Integration: SQL Server real en Docker (testcontainers)
  ❌ Unit con mocks de DB: no detectan queries mal formadas

api/routes.py:
  ✅ Integration: FastAPI TestClient + httpx
  ❌ Unit aislado: no prueba el pipeline completo request→response
```

### 3. Coverage targets

```text
3 meses: 40% coverage
  - downloader: 80%
  - parser/fuente_a: 70%
  - db/repository: 80%
  - api/routes: 80%
  - resto: 0% (no tocar hasta que haya bugs)

12 meses: 70% coverage
  - Módulos core: 85%+
  - Módulos auxiliares: 50%+
  - main.py: tests de integración (no unitarios)
```

### 4. Testability improvements

```python
# Antes (difícil de testear):
def descargar_url(url):
    response = requests.get(url, timeout=10)
    return response.text  # No se puede testear sin URL real

# Después (testeable):
class Downloader:
    def __init__(self, http_client: httpx.AsyncClient):
        self._client = http_client  # Inyección de dependencias

    async def descargar_url(self, url: str) -> str:
        response = await self._client.get(url, timeout=10)
        response.raise_for_status()  # Manejo explícito de errores
        return response.text

# En test:
async def test_descargar_con_timeout():
    mock_client = httpx.AsyncClient(transport=MockTransport(...))
    downloader = Downloader(mock_client)  # Fácil de mockear
    with pytest.raises(TimeoutError):
        await downloader.descargar_url("http://test.com")
```

**Trade-off principal:** Agregar inyección de dependencias mejora testability pero agrega complejidad. Para `downloader.py` vale la pena (8 bugs). Para `utils.py` no (0 bugs). No todo necesita ser testeable al mismo nivel.
</details>

---

## 📝 Escenario 2: Test doubles — ¿mock, stub, fake o real?

### Contexto

Tenés que testear este flujo:

```python
def procesar_pipeline(fuente_id: int) -> PipelineResult:
    # 1. Descargar HTML de la fuente
    html = downloader.descargar(fuente_id)

    # 2. Validar estructura contra schema conocido
    schema = schema_repo.obtener_schema(fuente_id)
    if not validador.validar(html, schema):
        raise SchemaChangedError(fuente_id)

    # 3. Parsear HTML a datos estructurados
    datos = parser.parsear(html, fuente_id)

    # 4. Insertar en DB con SCD2
    db.insertar_scd2(fuente_id, datos)

    # 5. Publicar evento de completado
    event_bus.publicar("scraping.completado", {"fuente_id": fuente_id})

    return PipelineResult(ok=True, registros=len(datos))
```

### Opciones para testear cada dependencia

| Dependencia | Opciones |
| :------------ | :--------- |
| `downloader.descargar()` | A — Mock completo, B — Fake HTTP server, C — URL real |
| `schema_repo.obtener_schema()` | A — Mock, B — Fake repositorio en memoria, C — SQLite real |
| `validador.validar()` | A — Mock, B — Validador real con fixtures |
| `parser.parsear()` | A — Mock, B — Parser real con HTML fijo |
| `db.insertar_scd2()` | A — Mock, B — Fake DB en memoria, C — SQL Server testcontainers |
| `event_bus.publicar()` | A — Mock, B — Fake bus en memoria, C — RabbitMQ testcontainers |

### Tu tarea

Para cada dependencia, elegí la opción correcta y justificá. No todas usan mock ni todas usan real.

<details>
<summary>🔍 Resolución posible</summary>

### Decisiones

```text
downloader.descargar():
  → B — Fake HTTP server (responses / pytest-httpserver)
  ✅ Prueba la lógica de HTTP (timeouts, retries, 429s)
  ❌ Mock de función (A) es demasiado frágil — acopla el test a la implementación
  ❌ URL real (C) es lento, frágil (la fuente puede estar caída) y requiere red

schema_repo.obtener_schema():
  → B — Fake repositorio en memoria
  ✅ Fácil de configurar, rápido, testea la interacción correctamente
  ❌ Mock (A) es aceptable pero no verifica que los schemas estén bien formados

validador.validar():
  → B — Validador real con HTML fijo
  ✅ La lógica de validación es justo lo que queremos testear
  ❌ Mock (A) derrota el propósito (no testea nada)

parser.parsear():
  → B — Parser real con HTML fijo
  ✅ Ídem validador — la lógica de parseo es lo que importa
  ❌ Mock (A) no testea el parser

db.insertar_scd2():
  → C — SQL Server testcontainers
  ✅ El SCD2 tiene lógica compleja (MERGE, ventanas de tiempo) que solo se prueba con DB real
  ❌ Mock (A) no detecta queries mal formadas
  ❌ Fake en memoria (B) no reproduce el comportamiento real de SQL Server

event_bus.publicar():
  → A — Mock
  ✅ Solo nos importa que se llame con los parámetros correctos
  ❌ RabbitMQ real es lento y complejo para test unitarios
  ❌ Fake en memoria puede esconder problemas de serialización
```

### Regla práctica para elegir test doubles

```text
¿La dependencia tiene lógica que quiero validar?
  Sí → Usá el real (o un fake que ejecute la misma lógica)
  No → Mock para verificar interacción

¿El real es lento, frágil o caro?
  Sí → Fake (misma interfaz, implementación simplificada)
  No → Real

¿Solo me importa que se llame con ciertos args?
  Sí → Mock
  No → Fake o Real
```

</details>

---

## 📝 Escenario 3: Diseñá la estrategia de testing del scraper

### Contexto

Equipo de 6 personas. El scraper tiene:

- **50 fuentes** con schemas distintos
- **Pipeline de 5 etapas** (descarga → validación → parseo → DB → publicación)
- **SQL Server** como DB principal
- **Kafka** para comunicación entre etapas
- **API REST** para consumidores externos
- **Cronjobs** programados

### Tu tarea

Diseñá la estrategia de testing completa. Incluí:

1. **Pirámide de testing** (proporción unit / integration / e2e)
2. **Qué testea cada nivel** con ejemplos concretos
3. **Cómo testear Kafka** sin un cluster real
4. **Cómo testear el scheduler** (tiempo, cronjobs)
5. **Frecuencia de ejecución** (cada commit, nightly, pre-release)

<details>
<summary>🔍 Resolución posible</summary>

### 1. Pirámide de testing

```text
                ┌───────┐
                │  E2E  │  5%  ← 1-2 tests por flujo crítico
               ┌┴───────┴┐
               │Integra-  │  25% ← Testcontainers + Kafka mock
               │tion      │
              ┌┴─────────┴┐
              │   Unit    │  70% ← Rápidos, paralelizables
              └───────────┘
```

**No es pirámide tradicional (más unit que integration).** En un scraper, la lógica más riesgosa está en la integración con sistemas externos (HTTP, DB, Kafka). Por eso tenemos más integration tests que en una app web típica.

### 2. Qué testea cada nivel

**Unit (70%):**

```python
# Parser sin dependencias externas
def test_parsear_precio_formato_argentino():
    html = "<span class='price'>$ 1.234,56</span>"
    result = parser_mercadolibre.parsear_precio(html)
    assert result == 1234.56

# Validación de schemas
def test_validar_checksum_cambia():
    schema_viejo = {"campos": ["precio", "titulo"]}
    schema_nuevo = {"campos": ["precio", "titulo", "descripcion"]}
    assert detectar_cambio_estructural(schema_viejo, schema_nuevo) is True
```

**Integration (25%):**

```python
# HTTP + parser combinados (mockeando la red, real el parser)
@responses.activate
def test_pipeline_fuente_completa():
    responses.get("https://fuente.com/data", body=HTML_FIXTURA)
    downloader = Downloader()
    parser = ParserFuenteA()

    html = downloader.descargar("https://fuente.com/data")
    datos = parser.parsear(html)

    assert len(datos) == 50
    assert datos[0]["titulo"] == "Producto de prueba"

# DB real con testcontainers
@pytest.mark.integration
def test_scd2_merge():
    scraper_db = SQLServerContainer()
    repo = ScrapedDataRepository(scraper_db.connection())
    repo.insertar_scd2(fuente_id=1, datos=[...])
    repo.insertar_scd2(fuente_id=1, datos=[...])  # Misma fuente, datos nuevos

    assert repo.obtener_versiones(1) == 2  # SCD2 creó 2 versiones
```

**E2E (5%):**

```python
# Pipeline completo con infraestructura real
@pytest.mark.e2e
def test_scraper_completo():
    # 1. Kafka container + SQL Server container
    # 2. Iniciar scheduler, workers, loader, API
    # 3. Publicar job de prueba
    # 4. Esperar a que el pipeline complete
    # 5. Verificar que los datos llegaron a la API

    kafka = KafkaContainer()
    db = SQLServerContainer()
    api = APIContainer()

    with kafka, db, api:
        api.publicar_job(fuente_id=1, url="https://test.com/data")
        time.sleep(10)  # Esperar processing
        response = requests.get(f"{api.url}/api/v1/datos?fuente=1")

        assert response.status_code == 200
        assert len(response.json()) > 0
```

### 3. Cómo testear Kafka sin cluster real

```python
# Para tests unitarios/integration: MockProducer/MockConsumer
from kafka import KafkaProducer

class MockKafkaProducer:
    def __init__(self):
        self.messages = []

    def send(self, topic, value, key=None):
        self.messages.append({
            'topic': topic,
            'key': key,
            'value': value,
            'timestamp': datetime.now()
        })

    def flush(self):
        pass  # No-op

# En test:
def test_worker_publica_evento():
    producer = MockKafkaProducer()
    worker = Worker(producer=producer)

    worker.procesar_fuente(42)

    assert len(producer.messages) == 1
    msg = producer.messages[0]
    assert msg['topic'] == 'scraping.processed'
    assert msg['key'] == '42'  # fuente_id como key

# Para tests de integración: testcontainers + Kafka
@pytest.mark.integration
def test_kafka_consume_produce():
    with KafkaContainer() as kafka:
        producer = KafkaProducer(bootstrap_servers=kafka.get_bootstrap_server())
        consumer = KafkaConsumer('test-topic', bootstrap_servers=kafka.get_bootstrap_server())

        producer.send('test-topic', b'test message')
        producer.flush()

        msg = next(consumer)
        assert msg.value == b'test message'
```

### 4. Cómo testear el scheduler

```python
# NO testear el scheduler real (cron, APScheduler con tiempo real)
# En vez de eso:

# 1. Testear la lógica de scheduling separada del tiempo
def test_proxima_ejecucion():
    scheduler = ScrapingScheduler()
    ahora = datetime(2026, 7, 15, 10, 0, 0)
    ultimo = datetime(2026, 7, 15, 4, 0, 0)

    proxima = scheduler.calcular_proxima(ultimo, frecuencia_h=6, desde=ahora)
    assert proxima == datetime(2026, 7, 15, 10, 0, 0)  # Ahora mismo

# 2. Testear que el scheduler llama al worker correcto
def test_scheduler_ejecuta_job():
    scheduler = ScrapingScheduler()
    mock_worker = MockWorker()
    scheduler.registrar_worker(mock_worker)

    scheduler.ejecutar(fuente_id=42)

    assert mock_worker.ultima_fuente == 42

# 3. Test de integración: scheduler + worker real (sin tiempo real)
def test_scheduler_con_cola():
    scheduler = ScrapingScheduler()
    cola = MockQueue()
    scheduler.cola = cola

    scheduler.programar(42)
    scheduler.tick()  # Avanza manual, no en tiempo real

    assert cola.pop() == 42
```

**Regla:** nunca uses `time.sleep()` en tests de scheduler. Usá un reloj virtual (`freezegun`, `time-machine`).

### 5. Frecuencia de ejecución

```text
Cada commit (CI, < 5 min):
  ✅ Unit tests (70%) — rápidos, paralelizados
  ✅ Integration tests rápidos (mock HTTP, fake repos)

Cada PR (CI, < 15 min):
  ✅ Unit + integration tests completos
  ✅ Linters + type checking
  ✅ Dependency audit

Nightly:
  ✅ E2E tests completos (Kafka + SQL Server containers)
  ✅ Performance benchmarks
  ✅ Security scan (pip-audit, bandit)

Pre-release:
  ✅ E2E + Performance + Security
  ✅ Smoke tests en staging (K8s real, no containers)
```

### Resumen de la estrategia

```text
Prioridad: downloader > parser core > DB > API > scheduler
Tipo: integration para lo que toca el mundo exterior, unit para lógica pura
Cobertura: 40% en 3 meses (módulos core), 70% en 12 meses
Test doubles: fake para DB real, mock para event bus, real para parser
Tiempo: no testees con time.sleep(), usá reloj virtual
Kafka: mock en unit, testcontainers en integration
```

---

## 📊 Rúbrica de autoevaluación

| Nivel | Escenario 1 | Escenario 2 | Escenario 3 |
| :------ | :------------ | :------------ | :------------ |
| 🟢 **Senior** | Prioriza por riesgo, no por facilidad. Distingue characterization test de unit test. Reconoce que 100% coverage es trampa. | Elige test double correcto para cada caso con justificación explícita. No abusa de mocks. | Diseña pirámide adaptada al contexto (más integration que una web app). Sabe cómo testear Kafka y schedulers sin time.sleep(). |
| 🟡 **Mid** | Empieza por lo fácil (utils) en vez de lo riesgoso (downloader). Usa mocks para todo. | Usa mock para todo por "es más fácil". No diferencia fake de mock. | Pirámide estándar (más unit) sin adaptar al contexto. No sabe testear Kafka. |
| 🔴 **Junior** | Quiere coverage 100% en 1 mes. No sabe por dónde empezar. | No conoce test doubles, o cree que mockear la DB siempre está bien. | Propone tests e2e para todo (lentos y frágiles). No conoce testcontainers. |

---

*Complementa la teoría de Testing Avanzado (07-testing-avanzado.md), Refactoring Strategies (21-refactoring-strategies.md) y Python Avanzado (09-python-avanzado.md).*
