# 🔧 Ejercicio: Refactoring Legacy Code

> **Tipo:** Refactoring Estratégico
> **Duración estimada:** 35-45 minutos
> **Objetivo:** Planificar y ejecutar un refactoring seguro de código legacy

---

## 📋 Consigna

Te pasan este código legacy. Es el scraper principal que procesa 5 fuentes. Funciona, pero cada vez que alguien lo toca aparecen bugs. Tu tarea NO es reescribirlo — es planificar un refactoring incremental.

```python
"""Scraper legacy para múltiples fuentes."""
import requests
from bs4 import BeautifulSoup
import csv
import json
from datetime import datetime
import os

# Configuración hardcodeada en el script
CARPETA_SALIDA = "/data/scraping"
FUENTES = [
    {"nombre": "boletin_nacional", "url": "https://boletin.gob.ar", "tipo": "html"},
    {"nombre": "boletin_provincia", "url": "https://ba.boletin.gob.ar", "tipo": "html"},
    {"nombre": "comercio_exterior", "url": "https://comercio.gob.ar/api/operaciones", "tipo": "json"},
    {"nombre": "precios", "url": "https://precios.gob.ar/api/precios", "tipo": "json"},
    {"nombre": "normativa", "url": "https://normativa.gob.ar", "tipo": "html"},
]

def hacer_request(url):
    """Hace request HTTP a una URL.
    Si falla, reintenta hasta 3 veces."""
    for i in range(3):
        try:
            r = requests.get(url, timeout=30)
            if r.status_code == 200:
                return r.text
            else:
                print(f"Error HTTP {r.status_code} en {url}, intento {i+1}")
        except Exception as e:
            print(f"Error {e} en {url}, intento {i+1}")
    return None

def parsear_html(texto, fuente):
    """Parsea HTML según la fuente."""
    soup = BeautifulSoup(texto, 'html.parser')
    
    if fuente["nombre"] == "boletin_nacional":
        items = []
        for row in soup.select('table.listado tr'):
            cols = row.find_all('td')
            if len(cols) >= 3:
                items.append({
                    'fuente': fuente["nombre"],
                    'fecha': cols[0].text.strip(),
                    'titulo': cols[1].text.strip(),
                    'url': cols[2].find('a')['href'] if cols[2].find('a') else '',
                    'scraped_at': datetime.now().isoformat()
                })
        return items
    
    elif fuente["nombre"] == "boletin_provincia":
        items = []
        for row in soup.select('div.listado-item'):
            items.append({
                'fuente': fuente["nombre"],
                'fecha': row.find('span', class_='fecha').text.strip() if row.find('span', class_='fecha') else '',
                'titulo': row.find('h3').text.strip() if row.find('h3') else '',
                'url': row.find('a')['href'] if row.find('a') else '',
                'scraped_at': datetime.now().isoformat()
            })
        return items
    
    elif fuente["nombre"] == "normativa":
        items = []
        for item in soup.select('article.norma'):
            items.append({
                'fuente': fuente["nombre"],
                'numero': item.find('span', class_='numero').text.strip() if item.find('span', class_='numero') else '',
                'titulo': item.find('h2').text.strip() if item.find('h2') else '',
                'fecha': item.find('time').text.strip() if item.find('time') else '',
                'url': item.find('a')['href'] if item.find('a') else '',
                'scraped_at': datetime.now().isoformat()
            })
        return items

def parsear_json(texto, fuente):
    """Parsea JSON según la fuente."""
    datos = json.loads(texto)
    items = []
    
    if fuente["nombre"] == "comercio_exterior":
        for op in datos.get('operaciones', []):
            items.append({
                'fuente': fuente["nombre"],
                'id_operacion': op.get('id', ''),
                'tipo': op.get('tipo', ''),
                'monto': op.get('monto', 0),
                'fecha': op.get('fecha', ''),
                'scraped_at': datetime.now().isoformat()
            })
    
    elif fuente["nombre"] == "precios":
        for prod in datos.get('productos', []):
            items.append({
                'fuente': fuente["nombre"],
                'producto': prod.get('nombre', ''),
                'precio': prod.get('precio', 0),
                'categoria': prod.get('categoria', ''),
                'fecha': prod.get('fecha_actualizacion', ''),
                'scraped_at': datetime.now().isoformat()
            })
    
    return items

def guardar_csv(items, nombre_fuente):
    """Guarda items en archivo CSV."""
    if not items:
        print(f"No hay items para {nombre_fuente}")
        return
    
    fecha = datetime.now().strftime("%Y%m%d")
    archivo = f"{CARPETA_SALIDA}/{nombre_fuente}_{fecha}.csv"
    
    keys = items[0].keys()
    with open(archivo, 'w', newline='', encoding='utf-8') as f:
        writer = csv.DictWriter(f, fieldnames=keys)
        writer.writeheader()
        writer.writerows(items)
    
    print(f"Guardados {len(items)} items en {archivo}")

def ejecutar():
    """Función principal."""
    print("=" * 60)
    print(f"Iniciando scraper legacy - {datetime.now()}")
    print("=" * 60)
    
    for fuente in FUENTES:
        print(f"\nProcesando: {fuente['nombre']}")
        print("-" * 40)
        
        texto = hacer_request(fuente['url'])
        if texto is None:
            print(f"✗ No se pudo obtener {fuente['nombre']}")
            continue
        
        try:
            if fuente["tipo"] == "html":
                items = parsear_html(texto, fuente)
            elif fuente["tipo"] == "json":
                items = parsear_json(texto, fuente)
            else:
                print(f"Tipo desconocido: {fuente['tipo']}")
                continue
            
            guardar_csv(items, fuente["nombre"])
            print(f"✓ {len(items)} items procesados")
            
        except Exception as e:
            print(f"✗ Error procesando {fuente['nombre']}: {e}")
    
    print("\n" + "=" * 60)
    print(f"Scraper finalizado - {datetime.now()}")

if __name__ == "__main__":
    ejecutar()
```

---

## 📝 Tu tarea

No te pedimos que reescribas el código (todavía). Tu tarea es **planificar el refactoring**.

1. **Identificá los problemas** de este código (bugs, mantenibilidad, seguridad, operaciones)
2. **Priorizá los cambios** (Must Have / Should Have / Nice to Have)
3. **Proponé una estrategia de refactoring** usando los patrones de la teoría (Strangler Fig, Feature Flags, Characterization Tests, etc.)
4. **Estimá el esfuerzo** de cada cambio

**No necesitas escribir el código refactorizado.** Necesitas el PLAN.

### Formato de respuesta

```text
## Problemas identificados

### 🔴 Must Have (crítico)
1. [Problema] → [Patrón de refactoring] → [Tiempo estimado]

### 🟡 Should Have (importante)
...

### 🟢 Nice to Have (deseable)
...

## Estrategia general
[Cómo vas a abordar el refactoring sin romper todo]
```

---

<details>
<summary>🔍 Resolución de ejemplo</summary>

## Problemas identificados

### 🔴 Must Have

1. **Sin tests** → No se puede refactorizar sin red de seguridad
   - Escribir characterization tests para cada fuente
   - Tiempo: ~4 horas

2. **Sin manejo de errores en parser** — `row.find('h3').text.strip()` crashea si no encuentra el elemento
   - Agregar validación con try/except por campo + logging
   - Tiempo: ~2 horas

3. **Config hardcodeada** — URLs, tipo de fuente, carpeta de salida
   - Externalizar a archivo de configuración (YAML/JSON) o variables de entorno
   - Tiempo: ~1 hora

4. **Salida a CSV sin estructura** — Cada fuente produce columnas distintas
   - Estandarizar schema común + columna JSON con datos específicos
   - Tiempo: ~3 horas

### 🟡 Should Have

1. **Monolito con parsing por tipo** — `parsear_html` y `parsear_json` centralizan todo
   - Strangler Fig: extraer un parser por fuente
   - Tiempo: ~6 horas (2h por fuente si hay 5)

2. **Sin HTTP Session** — Cada request abre/cierra conexión
   - Agregar `requests.Session()`
   - Tiempo: ~30 min

3. **Sin logging estructurado** — Prints que no se pueden buscar
   - Migrar a `structlog` o logging estándar
   - Tiempo: ~1 hora

4. **Sin retry con backoff** — Reintenta 3 veces sin esperar
   - Agregar `tenacity` o backoff manual
   - Tiempo: ~30 min

### 🟢 Nice to Have

1. **Type hints** — Tiempo: ~1 hora
2. **Docstrings** — Tiempo: ~1 hora
3. **Métricas Prometheus** — Tiempo: ~2 horas
4. **Containerización** — Tiempo: ~2 horas

### Estrategia

**Strangler Fig + Characterization Tests:**

1. Primero, characterization tests que capturen el output actual de cada fuente (sin tests, no tocamos nada)
2. Después, extraer un parser por fuente, usando el Strangler Fig: el router decide qué parser usar según la fuente
3. Migrar una fuente por vez, testeando cada migración
4. Una vez migradas todas, eliminar el código legacy de parsing centralizado

Esto permite refactorizar sin detener el scraper y sin big bang.
</details>

---

*Este ejercicio complementa la teoría de Refactoring Strategies y Technical Debt.*
