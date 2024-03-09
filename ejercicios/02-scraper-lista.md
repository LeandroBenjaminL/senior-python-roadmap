# 🥋 Ejercicio 2: Scraper de lista PEP

## Consigna

📖 **In English:** Given this price list HTML, extract product names, prices, and categories. Handle pagination by detecting the next page link and following it.


Este JSON es la respuesta de una API de listas PEP (Personas Expuestas Políticamente). Escribí una función que lo procese y lo prepare para insertar en SQL Server.

```python
respuesta_api = {
    "status": "success",
    "data": [
        {
            "nombre": "Juan Carlos Gómez",
            "documento": "DNI 20123456",
            "cargo": "Ministro de Economía",
            "organismo": "Ministerio de Economía",
            "fecha_inicio": "2023-12-10",
            "fecha_fin": None,  # None = cargo vigente
            "nivel": "Nacional"
        },
        {
            "nombre": "María Laura Fernández",
            "documento": "DNI 30123456",
            "cargo": "Directora Nacional de Compliance",
            "organismo": "Ministerio de Justicia",
            "fecha_inicio": "2024-03-01",
            "fecha_fin": "2025-12-31",
            "nivel": "Nacional"
        },
        {
            "nombre": "Pedro Martínez",
            "documento": None,  # Faltó el documento
            "cargo": "Secretario de Comercio",
            "organismo": "Secretaría de Comercio",
            "fecha_inicio": "2025-06-01",
            "fecha_fin": None,
            "nivel": "Nacional"
        },
    ]
}
```

**Escribí:** `procesar_lista_pep(respuesta: dict) -> tuple[list[dict], list[str]]`

Que devuelva:

1. Lista de dicts limpios listos para insertar
2. Lista de errores/warnings (registros que se saltearon)

**Reglas:**

- Si falta documento, saltear ese registro con warning
- Si `fecha_fin` es None, poner string vacío
- Agregar `hash_contenido`: SHA256 del nombre + documento
- Agregar `fecha_procesamiento`: datetime actual ISO

## ✅ Checklist

- [ ] Función con type hints
- [ ] Saltea registros inválidos con warning
- [ ] Genera hash SHA256
- [ ] logging (no print)
- [ ] datetime actual

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

