# 🥋 Ejercicio 1: Scraper de boletín oficial

## Consigna

📖 **In English:** Write a function that extracts data from this simulated official bulletin HTML. Use BeautifulSoup selectors to find the publication date, resolution titles, and resolution numbers.


Dado este HTML de un boletín oficial simulado, escribí una función que extraiga los datos.

```html
<div class="boletin">
  <p class="fecha">Publicado: 15/06/2026</p>
  <h2>Resoluciones de la fecha</h2>
  <table id="resoluciones">
    <thead>
      <tr>
        <th>Número</th>
        <th>Título</th>
        <th>Departamento</th>
        <th>PDF</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>RES-2026-123</td>
        <td>Designación Director Nacional de Compliance</td>
        <td>Ministerio de Justicia</td>
        <td><a href="/pdfs/res123.pdf">Descargar</a></td>
      </tr>
      <tr>
        <td>RES-2026-124</td>
        <td>Renuncia Cargo Subsecretario</td>
        <td>Ministerio de Economía</td>
        <td><a href="/pdfs/res124.pdf">Descargar</a></td>
      </tr>
      <tr>
        <td>DISPO-2026-45</td>
        <td>Inscripción Registro Proveedores</td>
        <td>Secretaría de Comercio</td>
        <td><a href="/pdfs/dispo45.pdf">Descargar</a></td>
      </tr>
    </tbody>
  </table>
</div>
```

**Escribí:** `parse_boletin(html: str) -> dict`

Que devuelva:

```python
{
    "fecha_publicacion": "15/06/2026",
    "resoluciones": [
        {
            "numero": "RES-2026-123",
            "titulo": "Designación Director Nacional de Compliance",
            "departamento": "Ministerio de Justicia",
            "pdf_url": "/pdfs/res123.pdf"
        },
        # ...
    ]
}
```

## Requisitos

- Type hints
- Manejo de HTML vacío
- Si no encuentra la tabla, devuelve lista vacía con log de error
- Si una fila no tiene la cantidad esperada de columnas, la saltea con warning

## ✅ Checklist

- [ ] Función escribe de memoria sin mirar teorías
- [ ] Type hints en parámetros y retorno
- [ ] Try/except o guard clause para tabla faltante
- [ ] Logging (no print)
- [ ] Maneja filas incompletas

```python


```

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

