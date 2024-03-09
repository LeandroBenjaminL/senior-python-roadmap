# 🧪 Testing Avanzado

> Tests no son solo "assert x == y". Un senior sabe usar mocks, testcontainers,
> property-based testing, y diseñar tests que atrapen bugs reales.
>
> **Peso en entrevista:** 🟡 Medio. No hacen 30 preguntas de testing, pero si
> mencionás Testcontainers o Hypothesis en la respuesta correcta, marcás diferencia.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | pytest avanzado | Fixtures, parametrize, conftest, marks |
| 2 | Mocking | unittest.mock, pytest-mock, MagicMock, patch, side_effect |
| 3 | Mockear HTTP | pytest-httpserver, responses, HTML fixtures |
| 4 | TestClient de FastAPI | Dependencies override, auth headers |
| 5 | Testcontainers | SQL Server real en container efímero |
| 6 | Property-based testing | Hypothesis, encontrar casos borde |
| 7 | Coverage | pytest-cov, umbrales, qué cubrir |
| 8 | TDD en la práctica | Red-Green-Refactor para scraping |
| 9 | Estrategia de tests para scrapers | Qué testear, qué no |
| 10 | En la entrevista | Lo que suma puntos |

---

## 1. 🎯 pytest avanzado

📖 **In English:** pytest is the standard Python testing framework. Advanced features: fixtures (reusable setup), parametrize (test multiple cases), conftest.py (shared fixtures), and markers (test categorization).


### 1.1 Fixtures con scope

```python
import pytest

@pytest.fixture(scope="session")     # se crea UNA VEZ para toda la sesión
def db_connection():
    conn = pyodbc.connect(CONN_STR)
    yield conn
    conn.close()

@pytest.fixture(scope="module")      # se crea UNA VEZ por módulo de test
def data_dir():
    return Path(__file__).parent / "fixtures"

@pytest.fixture(scope="function")    # se crea ANTES de cada test (default)
def fresh_product():
    return {"id": "P001", "nombre": "Test", "precio": 100.0}
```

| Scope | Cuándo usarlo |
|:------|:--------------|
| `session` | Conexiones costosas (DB, HTTP client) |
| `module` | Datos compartidos en un archivo de tests |
| `class` | Tests dentro de una clase |
| `function` | Estado limpio por test (default) |

### 1.2 Yield fixtures (setup + teardown)

```python
@pytest.fixture
def temp_db():
    # setup
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE productos (id INT, precio FLOAT)")
    yield conn
    # teardown
    conn.close()
```

### 1.3 Parametrize

```python
@pytest.mark.parametrize("input,expected", [
    ("$1.000,00", 1000.00),
    ("USD 500.50", 500.50),
    ("1,234.56", 1234.56),
    ("", None),                         # caso borde
])
def test_parse_price(input, expected):
    assert parse_price(input) == expected
```

### 1.4 conftest.py

Las fixtures definidas en `conftest.py` están disponibles para **todos** los tests del mismo directorio y subdirectorios.

```
tests/
├── conftest.py              # fixtures globales (cliente HTTP, DB connection)
├── test_scraper.py
└── integration/
    ├── conftest.py          # fixtures solo para integración (Testcontainers)
    └── test_db_integration.py
```

### 1.5 Marks

```python
@pytest.mark.slow              # tests lentos
@pytest.mark.integration       # tests de integración
@pytest.mark.skip(reason="API no disponible")
@pytest.mark.xfail(strict=True)  # se espera que falle (strict = si pasa, test falla)
```

```bash
pytest -m "not slow"           # correr solo tests rápidos
pytest -m "integration"        # correr solo tests de integración
```

---

## 2. 🎭 Mocking

📖 **In English:** Mocking replaces real objects with test doubles. Use unittest.mock to simulate external services, database calls, or HTTP requests. This isolates the code under test.


### 2.1 unittest.mock

```python
from unittest.mock import MagicMock, patch

# mock de una función
mock_get = MagicMock(return_value={"precio": 100})
with patch("mi_modulo.obtener_precio", mock_get):
    resultado = procesar()     # dentro, llama a obtener_precio → recibe el mock
```

### 2.2 pytest-mock

```python
# pytest-mock provee el fixture `mocker`
def test_scraper(mocker):
    mock_resp = MagicMock()
    mock_resp.status_code = 200
    mock_resp.json.return_value = {"productos": [...]}
    mock_resp.raise_for_status = MagicMock()

    mocker.patch("httpx.Client.get", return_value=mock_resp)

    scraper = Scraper()
    resultado = scraper.fetch("https://api.com")
    assert len(resultado) > 0
```

### 2.3 side_effect — simular errores

```python
def test_retry_on_429(mocker):
    # Primer intento → 429, segundo → 200
    mock_get = MagicMock(
        side_effect=[
            HTTPStatusError("429 Too Many"),   # primer llamado
            MagicMock(status_code=200, json=lambda: {"data": "ok"}),  # segundo
        ]
    )
    mocker.patch("httpx.Client.get", mock_get)

    scraper = ResilientScraper(max_retries=2)
    resultado = scraper.fetch("https://api.com")
    assert resultado == {"data": "ok"}
    assert mock_get.call_count == 2
```

### 2.4 Patching objetos y métodos

```python
# Patch de objeto completo
mocker.patch("requests.Session")

# Patch de método específico
mocker.patch.object(MyClass, "metodo", return_value=42)

# Patch con contexto
with patch("mi_modulo.funcion") as mock_func:
    mock_func.return_value = "mockeado"
    resultado = mi_modulo.procesar()
```

---

## 3. 🌐 Mockear HTTP

📖 **In English:** Mock HTTP requests with responses library or httpx.mock. Simulate different status codes, timeouts, and response bodies without hitting real servers. Essential for testing scrapers.


### 3.1 pytest-httpserver

Para tests de scraping donde necesitás un servidor HTTP real pero controlado:

```python
def test_scraper_with_server(httpserver):
    # Registrar respuesta
    httpserver.expect_request("/productos", method="GET").respond_with_json(
        {"productos": [{"id": 1, "nombre": "Test"}]}
    )

    scraper = Scraper()
    resultado = scraper.fetch(httpserver.url_for("/productos"))

    assert resultado["productos"][0]["nombre"] == "Test"
```

**Ventaja sobre mocks:** estás llamando a `httpx.get()` de verdad, solo que el server es local y controlado. Atrapás errores de serialización, encoding, etc.

### 3.2 HTML fixtures

Guardar HTML real de sitios objetivo como archivos de fixture:

```
tests/
└── fixtures/
    ├── boletin_oficial.html       # HTML real descargado
    ├── mercadolibre_resultados.html
    └── error_429.html              # respuesta de error
```

```python
@pytest.fixture
def boletin_html():
    path = Path(__file__).parent / "fixtures" / "boletin_oficial.html"
    return path.read_text(encoding="utf-8")

def test_scraper_parse(boletin_html, mocker):
    # mockear la HTTP call, devolver HTML real
    mocker.patch("httpx.get", return_value=MagicMock(text=boletin_html))
    scraper = Scraper()
    resultado = scraper.fetch("https://boletinoficial.gob.ar")
    assert len(resultado) > 0
```

### 3.3 Flight recorder pattern

Guardar HTML **cuando falla**, no solo cuando testeás:

```python
class FlightRecorder:
    def __init__(self, path: Path = Path("flight_recorder")):
        self.path = path
        self.path.mkdir(exist_ok=True)

    def save(self, url: str, html: str, error: str | None = None):
        timestamp = datetime.now().isoformat()
        safe_url = re.sub(r'[^a-zA-Z0-9]', '_', url)[:50]
        filename = f"{timestamp}_{safe_url}.html"
        (self.path / filename).write_text(html, encoding="utf-8")

# Se guarda cuando el scraper falla
flight_recorder.save(url, html, error=str(e))
# Después lo usás como HTML fixture para el test que arregla el bug
```

---

## 4. ⚡ TestClient de FastAPI

📖 **In English:** FastAPI's TestClient allows testing endpoints without a running server. Use it to send requests and assert on responses, status codes, headers, and JSON bodies.


### 4.1 Test básico

```python
from fastapi.testclient import TestClient

def test_health_endpoint():
    client = TestClient(app)
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

### 4.2 Override de dependencias

```python
from fastapi import Depends

# En la app:
async def get_db():
    async with pool.acquire() as conn:
        yield conn

@app.get("/productos/{id}")
async def get_producto(id: str, db=Depends(get_db)):
    ...

# En el test:
async def mock_get_db():
    # usar SQLite o base en memoria
    yield mock_conn

def test_get_producto():
    app.dependency_overrides[get_db] = mock_get_db
    client = TestClient(app)
    response = client.get("/productos/P001")
    assert response.status_code == 200
    app.dependency_overrides.clear()
```

### 4.3 Auth headers

```python
def test_scrape_endpoint_with_auth():
    client = TestClient(app)
    response = client.post(
        "/scrape/v1/trigger",
        json={"url": "https://ejemplo.com"},
        headers={"Authorization": "Bearer test_token"},
    )
    assert response.status_code == 200
```

---

## 5. 🐳 Testcontainers

📖 **In English:** Testcontainers runs real databases (PostgreSQL, SQL Server) in Docker containers for integration tests. Tests start a fresh container, run queries, and destroy it after. No mocks needed for database testing.


### 5.1 ¿Por qué?

Testear con SQLite en memoria y asumir que el MERGE de T-SQL funciona igual es **mentira**. SQLite no tiene `MERGE`, `OUTPUT`, `Window Functions`, etc. Necesitás el motor real.

Testcontainers levanta **contenedores Docker efímeros** desde el test:

```python
from testcontainers.mssql import SqlServerContainer

def test_merge_product():
    with SqlServerContainer("mcr.microsoft.com/mssql/server:2022-latest") as mssql:
        conn = pyodbc.connect(mssql.get_connection_url())
        cursor = conn.cursor()

        # Setup
        cursor.execute("""
            CREATE TABLE Productos (
                id VARCHAR(10) PRIMARY KEY,
                precio DECIMAL(10,2),
                updated_at DATETIME DEFAULT GETDATE()
            )
        """)
        conn.commit()

        # Test MERGE
        repo = ProductoRepository(conn)
        repo.upsert({"id": "P001", "precio": 100.0})
        repo.upsert({"id": "P002", "precio": 200.0})
        repo.upsert({"id": "P001", "precio": 150.0})  # update

        # Verificar
        cursor.execute("SELECT COUNT(*) FROM Productos")
        assert cursor.fetchone()[0] == 2  # solo 2 productos, no 3
```

### 5.2 Fixture con Testcontainers

```python
import pytest
from testcontainers.mssql import SqlServerContainer

@pytest.fixture(scope="module")
def sqlserver():
    with SqlServerContainer("mcr.microsoft.com/mssql/server:2022-latest") as mssql:
        conn = pyodbc.connect(mssql.get_connection_url())
        # Setup esquema
        conn.execute("CREATE TABLE ...")
        conn.commit()
        yield conn
```

### 5.3 ¿Qué podés testear con Testcontainers?

| Base/Servicio | Container | Para qué |
|:--------------|:----------|:---------|
| SQL Server | `mcr.microsoft.com/mssql/server:2022-latest` | Validar MERGE, SCD2, CTEs |
| PostgreSQL | `postgres:16` | Async con asyncpg |
| Redis | `redis:7` | Colas, caché |
| Kafka | `confluentinc/cp-kafka:latest` | Streaming de eventos |
| LocalStack | `localstack/localstack` | Mock de AWS (S3, SQS) |

---

## 6. 🔍 Property-based testing (Hypothesis)

📖 **In English:** Hypothesis generates many random inputs to find edge cases you didn't think of. Instead of writing example-based tests, you define properties that must always hold true.


### 6.1 ¿Qué es?

En vez de escribir tests con inputs fijos, **dejás que Hypothesis genere miles de inputs aleatorios** y verificás propiedades invariantes.

```python
from hypothesis import given, strategies as st

@given(st.floats(min_value=0, max_value=1e6))
def test_precio_nunca_es_negativo(precio):
    resultado = formatear_precio(precio)
    assert "$" in resultado
    assert float(resultado.replace("$", "").replace(",", "")) >= 0
```

### 6.2 Ejemplo real para scraping

```python
from hypothesis import given, strategies as st

# Estrategias personalizadas
precios_str = st.text(
    alphabet="0123456789.,$USDdólares ",
    min_size=1, max_size=20
)

@given(precios_str)
def test_parse_price_never_crashes(raw_price):
    """El parser de precios nunca debe crashear, sin importar qué basura reciba."""
    try:
        resultado = parse_price(raw_price)
        if resultado is not None:
            assert isinstance(resultado, (int, float))
            assert resultado >= 0
    except Exception as e:
        # Solo aceptamos errores específicos de formato inválido
        assert "no es un precio válido" in str(e)
```

### 6.3 Encontrar casos borde que no imaginaste

```python
@given(st.lists(st.dictionaries(
    keys=st.text(min_size=1, max_size=10),
    values=st.one_of(st.integers(), st.text(), st.none()),
    min_size=1, max_size=20
)))
def test_normalize_sin_crash(data):
    """El normalizador de datos no crashea con ninguna estructura."""
    resultado = normalize_product_data(data)
    assert isinstance(resultado, list)
```

**Hypothesis encuentra:** strings vacíos, None, enteros negativos, floats NaN, caracteres Unicode raros, diccionarios anidados, listas vacías... cosas que nunca se te ocurrirían como casos de test.

### 6.4 Cuándo usarlo

- **Parsers**: precios, fechas, IDs — formatos que vienen de fuentes externas no confiables
- **Validadores**: funciones que procesan datos scrapeados
- **Transformaciones**: normalización, limpieza, encoding
- **Serialización/deserialización**: roundtrip tests (X → serialize → deserialize → debe ser == X)

---

## 7. 📊 Coverage

📖 **In English:** Coverage measures which lines of code are executed during tests. Use pytest-cov. Aim for 80%+ coverage, but focus on critical paths (scraping logic, data validation) over trivial code.


### 7.1 pytest-cov

```bash
pytest --cov=src --cov-report=term-missing --cov-report=html
```

| Flag | Qué hace |
|:-----|:---------|
| `--cov=src` | Medir coverage del directorio `src/` |
| `--cov-report=term-missing` | Mostrar en terminal + líneas no cubiertas |
| `--cov-report=html` | Generar reporte HTML interactivo |
| `--cov-fail-under=80` | Falla si coverage < 80% |

### 7.2 Qué cubrir (y qué no)

```text
✅ Cobertura obligatoria (>90%):
  - Parsers (precios, fechas, IDs)
  - Validadores (Pydantic models)
  - Funciones de transformación
  - Manejo de errores

✅ Cobertura recomendada (>70%):
  - Endpoints de API
  - Lógica de negocios
  - Repositorios (con mock o testcontainers)

❌ No cubrir ciegamente:
  - Código trivial (getters, setters)
  - Código que va a cambiar pronto
  - Lo que no justifica el esfuerzo del test
```

### 7.3 Umbrales

```ini
# setup.cfg
[tool:pytest]
min_cov = 80           # mínimo global
cov_fail_under = 80
```

---

## 8. 🔄 TDD en la práctica

📖 **In English:** Test-Driven Development: write a failing test first (RED), write minimal code to pass it (GREEN), then refactor (REFACTOR). This ensures testable code and prevents regressions.


### 8.1 Red-Green-Refactor para scraping

```python
# 1. RED — escribir test que falla
def test_parse_price_with_commas():
    assert parse_price("1.500,00") == 1500.00

# 2. GREEN — implementación mínima
def parse_price(raw: str) -> float | None:
    return float(raw.replace(".", "").replace(",", "."))

# 3. REFACTOR — mejorar
def parse_price(raw: str) -> float | None:
    if not raw or not isinstance(raw, str):
        return None
    # Argentina: puntos como separador de miles, coma decimal
    clean = raw.replace("$", "").replace("USD", "").strip()
    clean = clean.replace(".", "").replace(",", ".")
    try:
        return round(float(clean), 2)
    except ValueError:
        return None

# 4. TRIANGULATE — más casos para afinar el algoritmo
@pytest.mark.parametrize("input,expected", [
    ("1.500,00", 1500.00),
    ("USD 500.50", 500.50),
    ("$ 1,234.56", 1234.56),      # formato US
    ("", None),
    ("GRATIS", None),
])
def test_parse_price_more_cases(input, expected):
    assert parse_price(input) == expected
```

### 8.2 TDD para bug fixes

Cuando reportan un bug, **primero escribí el test que reproduce el bug**, después arreglalo:

```python
# Test que falla → reproduce el bug
def test_parse_price_with_extra_spaces():
    assert parse_price("$ 1.500 , 00") == 1500.00
    # El parser actual crashea con espacios antes de la coma
```

---

## 9. 📋 Estrategia de tests para scrapers

📖 **In English:** Scraper test strategy: unit test parsers with known HTML, integration test the full pipeline with Testcontainers, property test for edge cases, and smoke tests against a staging source.


### 9.1 Pirámide de tests

```
        ╱╲
       ╱ E2E ╲         ← muy pocos (1-2): test de integración real contra el sitio
      ╱────────╲
     ╱ Integration╲    ← algunos: Testcontainers + SQL Server real
    ╱──────────────╲
   ╱   Unit tests   ╲  ← muchos: mocks, fixtures, parametrize, hypothesis
  ╱──────────────────╲
```

### 9.2 Checklist: qué testear en un scraper

| Componente | Qué testear | Cómo |
|:-----------|:------------|:-----|
| **HTTP client** | Timeout, retry, backoff, 429, 500 | pytest-httpserver + mocks |
| **Parser** | HTML válido, HTML mal formado, HTML vacío | HTML fixtures + Hypothesis |
| **Validator (Pydantic)** | Campos faltantes, tipos incorrectos, rangos | Pydantic models + parametrize |
| **Repository (DB)** | MERGE, SCD2, OUTPUT, concurrencia | Testcontainers |
| **API endpoint** | Auth, validación, errores | TestClient + dependecy override |
| **Full pipeline** | Scraper → Parser → Validator → DB | Testcontainers + mocks HTTP |

### 9.3 Anti-patrones

| Anti-patrón | Por qué | En su lugar |
|:------------|:--------|:------------|
| Test que depende de otro test | Si falla el primero, cascan todos | Cada test es independiente |
| Mock de todo (incluso lo trivial) | Tests frágiles que rompen con cada refactor | Mockeá la frontera del sistema (HTTP, DB), no el código interno |
| HTML real en el test (sin fixture) | Test lento, frágil, depende de red | Guardar HTML como fixture |
| Assert de todo el HTML | Difícil de mantener | Assert de datos específicos con selectores |

---

## 10. 🎯 En la entrevista

📖 **In English:** For the interview: explain the testing pyramid (unit/integration/e2e), when to mock vs use real dependencies, and how Testcontainers helps test database interactions without mocks.


| Decí esto... | Muestra que... |
|:-------------|:---------------|
| _"Testeo el MERGE contra SQL Server real con Testcontainers"_ | No confiás en mocks de base de datos |
| _"Uso Hypothesis para testear el parser de precios con datos generados aleatoriamente"_ | Encontraste bugs que nadie más encontró |
| _"Cada scraper tiene un fixture de HTML real para los tests"_ | Sabés cómo testear scraping sin depender de red |
| _"Cuando reportan un bug, primero escribo el test que lo reproduce"_ | Hacés TDD de verdad, no solo lo predicas |
| _"Tengo un flight recorder que guarda el HTML cuando falla en producción"_ | Pensaste en debugabilidad post-mortem |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
|:---------|:-----------------|
| ¿Cómo testearías un scraper sin pegarle al sitio real? | Guardás HTML como fixture, mockeás HTTP con pytest-httpserver, y testeás el parser con esos HTMLs. |
| ¿Cómo validás que el MERGE de SQL Server funciona? | Testcontainers: levanto SQL Server real en container, ejecuto el MERGE, verifico los datos, lo destruyo. |
| ¿Cómo encontrás casos borde que no imaginaste? | Property-based testing con Hypothesis: genero inputs aleatorios y verifico invariantes. |
| ¿Cuánto coverage es suficiente? | 80% es un piso. Pero más importante que el número: testeá las partes críticas (parsers, validadores, DB operations). |

---

> **Resumen:** Testing no es "escribir asserts". Es diseñar una estrategia que atrape bugs antes de que lleguen a producción. Testcontainers + Hypothesis + HTML fixtures son el combo que marca diferencia entre un junior que escribe tests y un senior que diseña una estrategia de testing.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| unit test | prueba unitaria | test a single function in isolation |
| integration test | prueba de integración | test components working together |
| mock | simulación | mock external dependencies |
| fixture | dato de prueba | pytest fixture for test setup |
| coverage | cobertura | code coverage percentage |
| TDD | desarrollo guiado por pruebas | Test-Driven Development |
| assertion | aserción | assert statement |
| parametrize | parametrizar | pytest.mark.parametrize |
