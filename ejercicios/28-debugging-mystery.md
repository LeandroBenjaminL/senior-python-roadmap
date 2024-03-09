# 🕵️ Ejercicio: Debugging Mystery — El caso del scraper fantasma

> **Tipo:** Debugging Forense
> **Duración estimada:** 30-40 minutos
> **Objetivo:** Diagnosticar un bug usando logs, métricas y evidencia — sin ejecutar código
> **Modalidad:** Te damos pistas de a una. Respondé antes de pasar a la siguiente.

---

## 📋 El caso

Un scraper de precios de productos funciona correctamente durante meses. De repente, **los precios empiezan a tener valores incorrectos** — no todos, algunos. Aproximadamente 1 de cada 50 productos tiene un precio que no coincide con el sitio web original.

El scraper usa:

- Playwright para renderizar la página
- Selectores CSS para extraer datos
- SQL Server para almacenar

No hay errores en los logs. No hay cambios en el código. No hubo deploy reciente.

---

## 🕵️ Pista 1 — Los datos

Revisás los datos en la DB y encontrás esto:

| Producto | Precio en DB | Precio en sitio web |
| :--------- | :------------: | :-------------------: |
| Monitor 27" | $1,299.99 | $1,299.99 ✅ |
| Teclado mecánico | $89.99 | $89.99 ✅ |
| Mouse inalámbrico | $45.50 | $45.50 ✅ |
| Auriculares Bluetooth | $0.00 | $159.99 ❌ |
| Webcam 4K | $0.00 | $249.99 ❌ |
| Hub USB-C | $0.00 | $69.99 ❌ |
| Parlante portátil | $99.99 | $99.99 ✅ |

**Patrón:** los productos con precio $0.00 son los que están mal. Y son todos productos de la misma categoría: "Audio y Video".

### Pregunta 1

**¿Cuál es tu primera hipótesis?** ¿Por qué los productos de "Audio y Video" tienen precio $0.00?

(No sigas hasta tener una hipótesis)

<details>
<summary>🔍 Ayuda (si necesitás)</summary>

Pensá en los selectores. ¿La categoría "Audio y Video" podría tener una estructura HTML distinta?
</details>

---

## 🕵️ Pista 2 — El código del parser

Revisás el parser. El selector para el precio es:

```python
price_el = page.query_selector('.product-price .current')
if price_el:
    price_text = price_el.text_content().strip()
    price = float(price_text.replace('$', '').replace(',', ''))
else:
    price = 0.0  # Si no encuentra el selector, precio 0
```

El selector `.product-price .current` funciona para la mayoría de los productos. Pero en "Audio y Video", el HTML es:

```html
<div class="product-price">
    <span class="old">$199.99</span>
    <span class="current">$159.99</span>
</div>
```

vs productos sin descuento:

```html
<div class="product-price">
    <span class="current">$1,299.99</span>
</div>
```

### Pregunta 2

**¿Por qué el parser devuelve $0.00 para productos con descuento?** (pista: el selector busca `.current` dentro de `.product-price`)

**¿Cuál es el fix correcto?**

<details>
<summary>🔍 Resolución Pista 2</summary>

### El bug

El selector `.product-price .current` debería funcionar para ambos casos — busca un span con clase `current` dentro de un div con clase `product-price`. Eso está bien.

**Entonces, ¿por qué falla?**

Pensá en QUÉ devuelve `page.query_selector()` cuando el elemento existe... pero el precio está renderizado por JavaScript.

### Posible causa

Playwright espera que la página esté completamente cargada, pero si el precio se carga via XHR/fetch después del render inicial de la página, `query_selector` puede encontrar el elemento VACÍO (el span existe pero sin texto todavía).

**¿Por qué solo en "Audio y Video"?** Porque esa categoría tiene más productos y tarda más en cargar los precios via XHR. El timeout de espera de Playwright no alcanza.

### Fix

```python
# Esperar a que el precio tenga texto, no solo a que el elemento exista
page.wait_for_selector('.product-price .current')
page.wait_for_function(
    "document.querySelector('.product-price .current').textContent.trim() !== ''"
)
price_el = page.query_selector('.product-price .current')
```

O mejor:

```python
# Esperar a que el texto del precio no esté vacío
price_el = page.wait_for_selector('.product-price .current', state='attached')
page.wait_for_function("el => el.textContent.trim() !== ''", price_el)
```

</details>

---

## 🕵️ Pista 3 — La causa raíz

Ahora que sabés que es un problema de **timing** (el precio se carga via XHR después del render), la pregunta es: **¿por qué funciona para la mayoría de los productos y solo falla para algunos?**

Revisás el código de inicialización de Playwright:

```python
def scrape_product(url):
    page = browser.new_page()
    page.goto(url, wait_until='networkidle')
    # ... acá extrae los datos
    page.close()
```

`wait_until='networkidle'` espera a que no haya requests de red por 500ms. En teoría, esto debería esperar a que los XHR terminen.

Pero en "Audio y Video", la página tiene un **slider de productos relacionados** que hace polling cada 30 segundos. Playwright nunca llega a `networkidle` porque siempre hay tráfico de red.

### Pregunta 3

**¿Cuál es la solución correcta?**

Opciones a considerar:

1. Cambiar `wait_until` a `'domcontentloaded'`
2. Aumentar el timeout de `wait_until='networkidle'`
3. Esperar a que el precio tenga texto antes de extraerlo
4. Usar `page.wait_for_selector('.product-price .current')`

¿Cuál combinación es la correcta?

<details>
<summary>🔍 Resolución final</summary>

### Análisis

`wait_until='networkidle'` es correcto para páginas que cargan todo via XHR. PERO no funciona si la página tiene polling continuo (requests periódicas). En ese caso, `networkidle` nunca se alcanza y Playwright termina timeout.

El scraper actual probablemente tiene un timeout default de 30s. Como `networkidle` nunca llega, el timeout se cumple y el scraper procede con la página **parcialmente cargada** — los precios de los XHR iniciales se cargaron, pero algunos elementos (los de carga más tardía o los del slider) no.

### Fix correcto

```python
def scrape_product(url):
    page = browser.new_page()
    
    # 1. Esperar a que el DOM esté listo (no toda la red)
    page.goto(url, wait_until='domcontentloaded')
    
    # 2. Esperar específicamente a los elementos que necesitamos
    page.wait_for_selector('.product-price .current', timeout=10000)
    
    # 3. Esperar a que tengan texto (no solo que existan)
    page.wait_for_function(
        "document.querySelector('.product-price .current')?.textContent.trim() !== ''",
        timeout=5000
    )
    
    # 4. Ahora extraer
    price_el = page.query_selector('.product-price .current')
    price_text = price_el.text_content().strip()
    # ...
```

**La lección:** No confíes solo en `wait_until`. Esperá específicamente a los elementos que necesitás, no a condiciones genéricas de la página.

### ¿Por qué funcionaba antes y ahora no?

Algo cambió en la fuente: agregaron un slider con polling, o cambiaron la carga de precios a XHR, o aumentaron el tiempo de carga. Sin deploy de por medio, esto es un cambio en la fuente — exactamente el tipo de bug que mata scrapers.

### Prevención

1. Validación post-parse: si el precio es $0.00, loguear WARNING y/o reintentar
2. Timeout individual por elemento, no timeout global
3. Monitoreo de precios en $0.00 como alerta

</details>

---

## 📊 Rúbrica

| Nivel | Proceso |
| :------ | :-------- |
| 🟢 **Senior** | Sigue evidencia hasta causa raíz, propone fix estructural (validación post-parse, monitoreo), identifica la lección general |
| 🟡 **Mid** | Encuentra el bug pero no la causa raíz sistémica, el fix es solo para este caso |
| 🔴 **Junior** | Prueba cambios al azar sin proceso, no usa las pistas disponibles |

---

*Este ejercicio complementa la teoría de Debugging Methodology.*
