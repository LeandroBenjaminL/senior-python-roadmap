# 🔍 Ejercicio: Code Review — Encontrá los problemas

> **Tipo:** Code Review Simulado
> **Duración estimada:** 20-30 minutos
> **Objetivo:** Encontrar bugs, problemas de seguridad, performance y mantenibilidad en un PR ajeno

---

## 📋 Consigna

Te llega este PR de un desarrollador del equipo. Hace code review como si fueras el Senior. Escribí tus comments como los pondrías en GitHub.

**Contexto:** Es un scraper nuevo para una fuente de datos de comercio exterior. El desarrollador es un junior con 6 meses en el equipo.

```python
"""Scraper para datos de comercio exterior."""
import requests
from bs4 import BeautifulSoup
import pyodbc
import json
from datetime import datetime

# Configuración
DB_SERVER = "prod-server.database.windows.net"
DB_NAME = "ComercioDB"
DB_USER = "admin"
DB_PASS = "Admin123!"
CONN_STR = f"DRIVER={{ODBC Driver 18 for SQL Server}};SERVER={DB_SERVER};DATABASE={DB_NAME};UID={DB_USER};PWD={DB_PASS}"

BASE_URL = "https://comercio.ejemplo.gob.ar"

def extraer_listado():
    """Obtiene listado de operaciones del día."""
    url = f"{BASE_URL}/operaciones"
    response = requests.get(url, timeout=30)
    
    if response.status_code != 200:
        print(f"Error HTTP: {response.status_code}")
        return []
    
    soup = BeautifulSoup(response.text, 'html.parser')
    operaciones = []
    
    for row in soup.select('table.operaciones tbody tr'):
        cols = row.find_all('td')
        if len(cols) >= 4:
            operaciones.append({
                'id': cols[0].text.strip(),
                'fecha': cols[1].text.strip(),
                'tipo': cols[2].text.strip(),
                'monto': cols[3].text.strip(),
            })
    
    return operaciones


def parsear_monto(monto_texto):
    """Convierte texto de monto a número."""
    limpio = monto_texto.replace('$', '').replace('.', '').replace(',', '.')
    return float(limpio)


def guardar_en_db(operaciones):
    """Guarda operaciones en SQL Server."""
    conn = pyodbc.connect(CONN_STR)
    cursor = conn.cursor()
    
    for op in operaciones:
        monto = parsear_monto(op['monto'])
        fecha = datetime.strptime(op['fecha'], '%d/%m/%Y').date()
        
        cursor.execute("""
            IF NOT EXISTS (SELECT 1 FROM Operaciones WHERE id_operacion = ?)
                INSERT INTO Operaciones (id_operacion, fecha, tipo, monto, created_at)
                VALUES (?, ?, ?, ?, GETDATE())
        """, op['id'], op['id'], fecha, op['tipo'], monto)
    
    conn.commit()
    conn.close()


def ejecutar():
    """Función principal."""
    print(f"Iniciando scraper de comercio exterior - {datetime.now()}")
    ops = extraer_listado()
    print(f"Se encontraron {len(ops)} operaciones")
    
    for op in ops:
        try:
            guardar_en_db([op])
            print(f"OK: {op['id']} - {op['tipo']} - ${op['monto']}")
        except Exception as e:
            print(f"ERROR: {op['id']} - {e}")
    
    print(f"Scraper finalizado - {datetime.now()}")

if __name__ == "__main__":
    ejecutar()
```

---

## 📝 Tu tarea

1. **Identificá todos los issues** que encuentres (bugs, seguridad, performance, mantenibilidad, operaciones)
2. **Escribí un comment para cada issue** como si fuera en GitHub review
3. **Decidí**: ✅ Approve, 🔄 Changes Requested, o ❌ Close
4. **Si pedís cambios**, priorizalos (Must Have / Should Have / Nice to Have)

---

## 🧠 Issues esperados

Cuando termines tu review, compará con esta lista.

<details>
<summary>🔴 Issues de Seguridad</summary>

1. **Credenciales hardcodeadas** — DB_USER y DB_PASS en el código. Esto es gravísimo en producción.
2. **Password en texto plano** — Admin123! directo en el código.
3. **Usuario admin** — Usar 'admin' en vez de una cuenta con permisos mínimos.
4. **SQL injection** — Las ? son parámetros (bien), pero no hay validación del input antes de insertar.

</details>

<details>
<summary>🟡 Issues de Performance</summary>

1. **Conexión abierta/cerrada por cada lote** — `guardar_en_db()` abre y cierra conexión cada vez.
2. **Sin batch INSERT** — Cada operación es un INSERT individual.
3. **Sin `requests.Session()`** — No reusa conexiones HTTP.
4. **Sin caché** — Si la misma URL se consulta dos veces, no hay caché.

</details>

<details>
<summary>🟢 Issues de Mantenibilidad</summary>

1. **Sin type hints** — Ninguna función tiene tipos.
2. **Sin docstrings útiles** — `"""Guarda operaciones en SQL Server."""` no dice nada útil.
3. **Print en vez de logging** — Prints que no se pueden buscar/filtrar en producción.
4. **Nombres en español mezclados** — Función en español, variables en español, inconsistente.
5. **Sin tests** — Cero tests de unidad o integración.
6. **Función `parsear_monto()` no se reusa** — Podría ser un utility compartido.

</details>

<details>
<summary>🔵 Issues de Operaciones</summary>

1. **Sin manejo de errores en HTTP** — Solo revisa status_code != 200. No maneja timeouts, 429, 503.
2. **Sin retry** — Si falla la conexión a la DB o la fuente, no reintenta.
3. **Sin logging de errores** — `print(f"ERROR: {e}")` no loggea el traceback.
4. **Sin healthcheck** — No hay endpoint /health para monitoreo.
5. **Sin métricas** — No hay manera de saber cuántas operaciones se procesaron, cuántas fallaron.

</details>

<details>
<summary>🟠 Issues de Diseño</summary>

1. **Acoplamiento HTTP + DB + lógica** — Todo mezclado en el mismo archivo.
2. **Sin separación de concerns** — La función `ejecutar()` orquesta todo sin abstracciones.
3. **Sin abstracción de fuente** — Si agregás otra fuente, tenés que copiar todo el archivo.
4. **Error handling frágil** — `try/except` genérico que traga errores.

</details>

---

## 📊 Decisión esperada

Este PR debería ser **Changes Requested** — hay demasiados issues críticos (seguridad, performance) como para aprobarlo. El tono debe ser constructivo: el código es de un junior y la review es una oportunidad de enseñanza.

---

*Este ejercicio complementa la teoría de Code Review y Liderazgo Técnico.*
