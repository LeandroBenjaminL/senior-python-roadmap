# 📝 Evaluación 7 — Testing Avanzado

> **Temas:** pytest, fixtures, mocking, Testcontainers, Hypothesis, coverage, TDD
> **Semana:** 7
> **Tiempo:** 35 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **35 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En pytest, una fixture con `scope="session"` se crea UNA VEZ para toda la ejecución de tests, ahorrando tiempo si es costosa (ej: conexión a DB).
V / F — Justificación:

**1.2** `unittest.mock.patch()` reemplaza un objeto por un MagicMock durante la ejecución de un test, restaurándolo automáticamente al final.
V / F — Justificación:

**1.3** Testcontainers levanta contenedores Docker reales para tests de integración, y los destruye al terminar.
V / F — Justificación:

**1.4** Hypothesis es una librería para generar datos aleatorios y probar que una función no crashea con ningún input.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Qué scope de fixture usarías para una conexión a SQL Server con Testcontainers?

- a) `function` — se crea y destruye por test
- b) `session` — se crea una vez para todos los tests
- c) `class` — se crea por clase de test
- d) `module` — se crea por archivo de test

**2.2** `pytest --cov=src --cov-fail-under=80` ¿qué hace?

- a) Corre solo los tests de coverage
- b) Corre tests y falla si el coverage es menor a 80%
- c) Corre tests solo de archivos en src/
- d) Falla si hay más de 80% de coverage

**2.3** En property-based testing con Hypothesis, ¿qué estás probando realmente?

- a) Que los tests corran rápido
- b) Que la función mantiene propiedades invariantes bajo cualquier input válido generado aleatoriamente
- c) Que la base de datos no tiene datos corruptos
- d) Que el código no tiene errores de sintaxis

**2.4** ¿Cuándo usarías `pytest -m "integration"`?

- a) Para correr tests que tienen el marker @pytest.mark.integration
- b) Para correr tests en modo verboso
- c) Para medir el tiempo de integración
- d) Para excluir tests lentos

---

## 3. Código (40 pts)

**3.1 (15 pts)** Escribí un test para un scraper que mockee la respuesta HTTP usando `pytest-httpserver` o `responses`. Testeá: respuesta 200 exitosa, respuesta 429 (rate limit), y timeout.

**3.2 (15 pts)** Escribí un fixture con Testcontainers que levante SQL Server y lo use en un test de MERGE.

**3.3 (10 pts)** Escribí un test con Hypothesis que valide que la función `parse_price()` no crashea con ningún formato de precio. La función acepta strings como "$1.000,00", "USD 500", "1,234.56".

---

## 4. Pregunta conceptual (24 pts)

**"Explicá la pirámide de testing: unit → integration → e2e. ¿Qué porcentaje de tests debería haber en cada capa? ¿Por qué un Senior prioriza los tests de integración sobre los e2e para un scraper?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** `scope="session"` crea la fixture una vez para toda la sesión de test. Ideal para conexiones costosas. Cuidado: los tests comparten estado, asi que no debe tener efectos laterales mutables.
**1.2:** **Verdadero.** `patch()` reemplaza durante el test y restaura automáticamente al salir (incluso con excepciones). Usa `@patch` como decorador o `with patch(...)` como context manager.
**1.3:** **Verdadero.** Testcontainers usa Testcontainers library para levantar containers Docker controlados programáticamente. Se destruyen al salir del context manager o al finalizar la sesión.
**1.4:** **Falso.** Hypothesis genera inputs aleatorios PERO busca violaciones de propiedades invariantes que definís. No es solo "no crashea" (aunque eso es parte). También prueba que la salida cumple con propiedades que definís.

### 2. Multiple Choice

**2.1:** **b.** La conexión Testcontainers debe ser `session` scope para evitar levantar un container SQL Server por cada test. Un container por sesión + resetear datos entre tests.
**2.2:** **b.** Corre tests con medición de coverage. Si el coverage de src/ es menor a 80%, el comando falla (exit code != 0).
**2.3:** **b.** Hypothesis prueba propiedades invariantes bajo cualquier input generado aleatoriamente. Por ejemplo: "siempre devuelve un float >= 0" o "aplicar parse dos veces es idempotente".
**2.4:** **a.** `pytest -m "integration"` corre solo los tests marcados con `@pytest.mark.integration`. Útil para separar tests rápidos de lentos.

### 3. Código

**3.1 Test con mock HTTP:**

```python
import pytest
from pytest_httpserver import HTTPServer

def test_scraper_200(httpserver: HTTPServer):
    httpserver.expect_request("/data").respond_with_json({"price": 100})
    result = scrape(httpserver.url_for("/data"))
    assert result["price"] == 100

def test_scraper_429(httpserver: HTTPServer):
    httpserver.expect_request("/data").respond_with_data(status=429)
    result = scrape_with_retry(httpserver.url_for("/data"))
    assert result is None  # falla después de N retries
```

**3.2 Testcontainers:**

```python
@pytest.fixture(scope="session")
def sqlserver():
    with SqlServerContainer("mcr.microsoft.com/mssql/server:2022-latest") as mssql:
        conn = pyodbc.connect(mssql.get_connection_url())
        yield conn

def test_merge(sqlserver):
    cursor = sqlserver.cursor()
    cursor.execute("CREATE TABLE test (id INT PRIMARY KEY, val INT)")
    cursor.execute("MERGE INTO test ...")  # testear MERGE contra DB real
```

**3.3 Hypothesis:**

```python
from hypothesis import given, strategies as st

@given(st.text(alphabet="0123456789.,$USD ", max_size=30))
def test_parse_price_no_crash(raw):
    try:
        result = parse_price(raw)
        if result is not None:
            assert isinstance(result, float) and result >= 0
    except ValueError:
        pass  # formato inválido es aceptable
```

### 4. Conceptual

**Pirámide de testing:**

- **Unit (70-80%):** tests rápidos, aislados, mockean externas. Atrapan errores de lógica.
- **Integration (15-25%):** tests con DB real, API real, containers. Atrapan errores de integración.
- **E2E (5-10%):** tests de borde a borde. Lentos, frágiles, caros.

**Para un scraper:** Senior prioriza integration tests sobre e2e porque:

1. Integration tests (Testcontainers + SQL Server real) atrapan errores de SQL, MERGE, SCD2 que unit tests no atrapan
2. E2E requieren ambientes reales (K8s, Kafka, red) → son lentos, frágiles, y difíciles de mantener
3. Un scraper bien testeado con unit + integration cubre ~95% de los casos

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Código | 40 | /40 |
| 4. Conceptual | 24 | /24 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: What is the difference between unit tests and integration tests? When should you use Testcontainers instead of mocks? Explain the TDD cycle (Red-Green-Refactor).
