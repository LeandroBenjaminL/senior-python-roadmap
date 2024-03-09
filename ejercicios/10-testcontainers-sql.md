# 🏋️ Ejercicio 10 — Testcontainers: SQL Server + MERGE + Hypothesis

> **Nivel 2 | Semana 7**
> **Temas:** Testcontainers, MERGE con OUTPUT, Hypothesis, property-based testing
> **Teoría relacionada:** `teoria/07-testing-avanzado.md` (secciones 5-6)

---

## 🎯 Objetivo


📖 **In English:** Write integration tests with Testcontainers to spin up a real SQL Server container. Test database interactions: insert, query, update, verify.

Escribir tests de integración que levanten SQL Server real en un contenedor Docker efímero (Testcontainers), ejecuten MERGE con OUTPUT, y usen Hypothesis para probar el parser de precios con datos aleatorios.

## 📝 Consigna

### 1. Testcontainer para SQL Server

```python
from testcontainers.mssql import SqlServerContainer
import pyodbc

def test_merge_inserta_nuevo_producto():
    """Probar que MERGE inserta cuando no existe el producto."""
    with SqlServerContainer("mcr.microsoft.com/mssql/server:2022-latest") as mssql:
        conn = pyodbc.connect(mssql.get_connection_url())
        cursor = conn.cursor()

        # Setup
        cursor.execute("""
            CREATE TABLE Productos (
                id VARCHAR(10) PRIMARY KEY,
                nombre VARCHAR(200),
                precio DECIMAL(10,2),
                updated_at DATETIME2 DEFAULT GETDATE()
            )
        """)
        conn.commit()

        # Test MERGE
        merge_sql = """
            MERGE INTO Productos AS target
            USING (SELECT ? AS id, ? AS nombre, ? AS precio) AS source
            ON target.id = source.id
            WHEN MATCHED THEN
                UPDATE SET precio = source.precio, nombre = source.nombre,
                           updated_at = GETDATE()
            WHEN NOT MATCHED THEN
                INSERT (id, nombre, precio) VALUES (source.id, source.nombre, source.precio)
            OUTPUT $action, inserted.id;
        """
        cursor.execute(merge_sql, ("P001", "Producto 1", 100.0))
        action, inserted_id = cursor.fetchone()

        assert action == "INSERT"
        assert inserted_id == "P001"
```

### 2. Fixture con Testcontainers

Creá un conftest.py que levante SQL Server una vez por sesión de test:

```python
# conftest.py
@pytest.fixture(scope="session")
def sqlserver():
    """Levantar SQL Server en container. Se destruye al finalizar la sesión."""
    with SqlServerContainer("mcr.microsoft.com/mssql/server:2022-latest") as mssql:
        conn = pyodbc.connect(mssql.get_connection_url())
        # Setup esquema
        _create_schema(conn)
        yield conn
```

### 3. Tests de MERGE

```python
def test_merge_actualiza_existente(sqlserver):
    """Probar que MERGE actualiza cuando el producto ya existe."""
    ...

def test_merge_scd2_cierra_version_anterior(sqlserver):
    """Probar SCD Type 2: cerrar versión anterior, crear nueva."""
    ...

def test_merge_concurrente_no_duplica(sqlserver):
    """Probar que dos MERGE concurrentes no crean duplicados."""
    ...
```

### 4. Hypothesis: parser de precios

```python
from hypothesis import given, strategies as st, settings

@given(st.text(
    alphabet="0123456789.,$USDdólares EUR€ ",
    min_size=1, max_size=30
))
@settings(max_examples=500)
def test_parse_price_nunca_crashea(raw_price):
    """Probar que parse_price no crashea con ningún input generado aleatoriamente."""
    try:
        result = parse_price(raw_price)
        if result is not None:
            assert isinstance(result, float)
            assert result >= 0
    except Exception as e:
        # Solo error esperado: formato inválido
        assert "no es un precio válido" in str(e)
```

### 5. Tests a escribir

- [ ] MERGE inserta cuando no existe
- [ ] MERGE actualiza cuando existe y cambió el precio
- [ ] MERGE no hace nada cuando existe y el precio no cambió
- [ ] MERGE + OUTPUT devuelve las acciones realizadas
- [ ] SCD2: cerrar versión anterior si cambia el precio
- [ ] SCD2: consultar precio histórico en una fecha
- [ ] Hypothesis: parse_price no crashea con inputs aleatorios
- [ ] Hypothesis: formatear_precio(idempotencia: aplicar dos veces debe dar igual)

## ✅ Criterios de aceptación

- [ ] `pytest -m integration` levanta SQL Server real en container y ejecuta tests
- [ ] Los tests de integración corren sin conexión externa (todo local)
- [ ] Hypothesis prueba 500 inputs aleatorios sin encontrar crash
- [ ] Los tests se pueden correr en CI (requiere Docker)
- [ ] Los containers se destruyen automáticamente al terminar

## 💡 Ayuda

- Necesitás Docker instalado para Testcontainers
- `pip install testcontainers[mssql]` o `testcontainers[all]`
- La primera vez descarga la imagen (~1.5GB), después es rápida
- `scope="session"` en la fixture evita levantar un container por cada test
- `pytest -k "test_merge"` corre solo tests de MERGE

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

