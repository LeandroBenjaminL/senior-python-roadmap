# 💰 Cost-Aware Architecture — Arquitectura con conciencia de costo

> Un Senior no solo sabe construir sistemas escalables — sabe **cuánto cuestan**. En entrevistas te van a preguntar "¿cuánto sale correr esto en la nube?" o "¿cómo reducirías costos sin afectar calidad?". Y en el día a día, nadie te va a dar un presupuesto infinito.
>
> **Peso en entrevista:** 🟡 Medio. No es la pregunta principal, pero cuando aparece, diferencia al candidato que entiende el negocio del que solo entiende tecnología.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Por qué importa el costo | No es solo un tema de finanzas |
| 2 | Modelos de costo en la nube | Compute, storage, network, data egress |
| 3 | Cómo estimar costos | De la arquitectura al número concreto |
| 4 | Patrones de optimización | Sin sacrificar calidad |
| 5 | Costo de operación | El costo invisible que nadie calcula |
| 6 | FinOps | El framework para gestionar costos en la nube |
| 7 | Costo de oportunidad en infra | Cuándo gastar más para ahorrar después |
| 8 | En la entrevista | Cómo hablar de costos como Senior |

---

## 1. 🤔 Por qué importa el costo

📖 **In English:** Cost awareness separates senior engineers from mid-level. The best technical solution is worthless if it bankrupts the company.

### 1.1 No es tu plata, pero es tu responsabilidad

```text
Mid: "Usemos Kubernetes con 10 nodos, 3 réplicas por servicio,
     base de datos con 500 GB de SSD, y 5 entornos distintos."

Senior: "Empecemos con Docker Compose en una VM. 2 servicios,
        base de datos con 50 GB. Cuando el negocio valide el producto,
        migramos a K8s. Si no validamos, no perdimos $2000/mes."
```

### 1.2 Las 3 preguntas que un Senior se hace

1. **¿Cuánto cuesta esta decisión ahora?** (costo directo)
2. **¿Cuánto va a costar en 6 meses si escalamos?** (costo proyectado)
3. **¿Cuánto cuesta NO tomar esta decisión?** (costo de oportunidad)

---

## 2. 📊 Modelos de costo en la nube

📖 **In English:** Cloud costs break down into compute, storage, network, and data egress. Each has its own pricing model and optimization strategies.

### 2.1 Compute

| Servicio | Modelo | Optimización |
| :--------- | :------- | :------------- |
| **VMs (EC2, VM)** | Pago por hora, reserved instances | Spot instances para workloads no críticos |
| **Containers (EKS, AKS, GKE)** | Pago por nodo + overhead de control plane | Autoscaling, spot nodes, rightsizing |
| **Serverless (Lambda, Functions)** | Pago por invocación + duración | Minimizar duración, optimizar cold starts |
| **App Service (PaaS)** | Pago por plan (tier) | Elegir el tier correcto, autoscaling |

### 2.2 Storage

| Tipo | Costo | Optimización |
| :----- | :------ | :------------- |
| **SSD (gp3)** | ~$0.08/GB/mes | Solo lo necesario, compresión |
| **HDD (st1)** | ~$0.045/GB/mes | Datos de acceso infrecuente |
| **Object Storage (S3, Blob)** | ~$0.023/GB/mes | Lifecycle policies, storage tiers |
| **Backups** | Similar al storage principal | Retención limitada, backups incrementales |

### 2.3 Network — el costo oculto

```text
Data egress (salida de datos de la nube):
  AWS: ~$0.09/GB
  Azure: ~$0.087/GB
  GCP: ~$0.12/GB

Data transfer entre availability zones:
  AWS: ~$0.01/GB en cada dirección

Data transfer dentro de la misma AZ:
  AWS: Gratis
```

**Implicancia para scraping:** si tu scraper descarga 100 GB/mes de datos y los procesa en la nube, el egress de los datos procesados (si los servís a clientes) puede costar más que el compute.

### 2.4 Data egress — el que mata presupuestos

```text
Scraper descarga 1 TB de HTML por mes desde internet:
  Ingress (entrada a la nube) → GRATIS en todos los cloud providers

Scraper procesa y sirve 500 GB de datos procesados a clientes:
  Egress (salida de la nube) → ~$45/mes en AWS

Si el scraper corre on-premise o en una VM barata:
  0$ de egress
```

---

## 3. 🧮 Cómo estimar costos

📖 **In English:** Cost estimation is a back-of-the-envelope calculation. It doesn't need to be exact — it needs to be in the right order of magnitude.

### 3.1 Framework de estimación

```text
Paso 1: Identificá los componentes
  - Compute: cuántos servidores/containers, de qué tamaño
  - Storage: cuántos GB de datos, qué tipo de storage
  - Network: cuánto tráfico entra/sale
  - Managed services: DBs, colas, caches

Paso 2: Estimá el uso base
  - Requests/día → requests/segundo
  - Datos scrapeados por request
  - Almacenamiento total por mes

Paso 3: Aplicá precios de referencia
  - VM t2.medium (2 vCPU, 4 GB): ~$30/mes
  - VM m5.large (2 vCPU, 8 GB): ~$70/mes
  - RDS db.t3.medium: ~$50/mes + storage
  - S3 Standard: ~$0.023/GB/mes

Paso 4: Multiplicá por 1.5 (buffer de realidad)
  Los estimates siempre se quedan cortos. Agregá 50% de buffer.
```

### 3.2 Ejemplo: scraper distribuido

```text
Componente                   Cantidad    Precio unitario    Total/mes
─────────────────────────────────────────────────────────────────────
VM para scraper (t3.medium)       2              $35           $70
VM para API (t3.small)            2              $20           $40
RDS SQL Server (db.t3.medium)     1              $70           $70
Redis Cache (cache.t3.micro)      1              $15           $15
Object Storage (100 GB)           1             $2.30          $2.3
Data egress (200 GB)              1              $18            $18
Load Balancer                     1              $20            $20
─────────────────────────────────────────────────────────────────────
Total estimado                                              $235.3/mes
Buffer 50%                                                   ~$350/mes
```

### 3.3 Cálculo rápido para entrevistas

```text
1. Compute: ~$30-50/mes por VM pequeña, ~$70-100/mes por VM mediana
2. DB: ~$50-100/mes por instancia manejada chica
3. Storage: ~$0.02-0.08/GB/mes según tipo
4. Egress: ~$0.09/GB (el más caro)
5. Kubernetes: ~$70-150/mes por nodo + ~$70/mes control plane
```

---

## 4. 🔧 Patrones de optimización

📖 **In English:** Cost optimization is not about being cheap — it's about not wasting money on resources that don't add value.

### 4.1 Compute

| Patrón | Ahorro estimado | Riesgo |
| :------- | :---------------- | :------- |
| **Spot instances** | 60-90% vs on-demand | Pueden ser terminados con 2 min aviso |
| **Rightsizing** | 20-40% | Bajo (solo ajustás tamaño) |
| **Autoscaling** | 30-50% (vs siempre encendido) | Medio (cold starts, capacity planning) |
| **Serverless (si aplica)** | 50-70% en workloads variables | Medio (vendor lock-in, cold starts) |
| **Reserved instances** | 30-60% vs on-demand | Bajo (compromiso 1-3 años) |

### 4.2 Storage

| Patrón | Cómo |
| :------- | :----- |
| **Compresión** | Comprimí HTML antes de guardar (gzip reduce ~80%) |
| **Lifecycle policies** | Datos viejos → storage más barato (S3 Standard → Glacier) |
| **Retention** | No guardés todo para siempre. Definí política de retención. |
| **Deduplication** | Si la misma URL se scrapea N veces, guardá el diff, no el HTML completo |

### 4.3 Network

| Patrón | Ahorro |
| :------- | :------- |
| **Mantener servicios en misma AZ** | ~$0.01/GB (tráfico entre AZs) |
| **CloudFront / CDN para servir datos** | Reduce egress cost ~50-80% |
| **Compresión de respuestas** | Reduce egress en ~80% |
| **Caché (Redis, CDN)** | Reduce llamadas a origen y egress |

### 4.4 Para el stack de scraping específicamente

```text
Scraper que descarga 10,000 páginas/día, ~100 KB cada una:
  → ~1 GB/día, ~30 GB/mes de ingress → GRATIS
  → Si servís datos procesados: 10 GB/mes egress → ~$0.90/mes

El costo REAL del scraper no es el egress, es el compute:
  - Procesar 10,000 páginas/día en una t3.medium: ~$35/mes
  - DB para almacenar resultados: ~$50-150/mes según volumen
  - Cache Redis: ~$15/mes

Total estimado: $100-200/mes para un scraper serio.
```

---

## 5. 💸 Costo de operación (el invisible)

📖 **In English:** The cost of running software is not just cloud bills. It's also the team's time, maintenance, and cognitive load.

### 5.1 Costos que nadie calcula

| Costo | Cómo estimarlo |
| :------ | :--------------- |
| **Tiempo de on-call** | $X/hora × horas de incidente × personas involucradas |
| **Mantenimiento** | ~20% del tiempo del equipo en mantener lo existente |
| **Onboarding** | ~2 semanas por nuevo dev para ser productivo |
| **Deuda técnica** | Tiempo extra en cada change, bugs recurrentes |
| **Vendor lock-in** | Costo de migrar si querés cambiar de proveedor |

### 5.2 Ejemplo

```text
Opción A: Usar AWS Lambda (serverless)
  Costo directo: ~$50/mes
  Costo operativo: ~2 horas/semana de mantenimiento (~$200/mes en salario)
  Total real: ~$250/mes

Opción B: Usar una VM
  Costo directo: ~$35/mes
  Costo operativo: ~4 horas/semana (OS updates, security, backups) (~$400/mes)
  Total real: ~$435/mes

→ Lambda es más barato en total real, aunque el costo directo sea mayor.
```

---

## 6. 📋 FinOps — El framework de gestión de costos

📖 **In English:** FinOps is the practice of managing cloud costs through collaboration between engineering, finance, and business teams.

### 6.1 Los 3 principios

```
1. Equipos son dueños de sus costos
   No es "un problema de finanzas". Cada equipo sabe cuánto gasta.

2. Decisiones basadas en datos de costos
   No es "esto es más barato". Mostrá los números.

3. Optimización continua
   No es "optimizamos una vez". Es parte del ciclo de desarrollo.
```

### 6.2 Qué un Senior puede implementar

```text
1. Tagging de recursos
   resource "aws_instance" "scraper" {
     tags = {
       Project    = "worldsys-scraper"
       Environment = "production"
       Team       = "data-engineering"
       Cost-Center = "DE-001"
     }
   }

2. Budgets y alertas
   Si el costo del proyecto supera $500/mes → alerta al equipo

3. Dashboards de costos
   Cada equipo ve su gasto actual vs presupuesto

4. Reviews periódicas
   Cada sprint: "¿estamos gastando lo que esperábamos?"
```

---

## 7. ⏳ Costo de oportunidad en infra

📖 **In English:** Sometimes spending MORE money saves money in the long run. Senior engineers understand this trade-off.

### 7.1 Cuándo gastar más

| Situación | Gastar más en | Ahorra |
| :---------- | :-------------- | :------- |
| Equipo chico, mucho por construir | Managed services (RDS, ElastiCache) | Tiempo del equipo en operación |
| Sistema crítico | Multi-AZ, redundancia | Costo de downtime |
| Escalamiento previsto | Reserved instances | 30-60% vs on-demand |
| Debugging lento | Mejor monitoreo (Datadog, Grafana Cloud) | Horas de debugging |
| Deployments lentos | CI/CD más rápido (más runners, caching) | Tiempo del equipo esperando |

### 7.2 La pregunta correcta

> **No te preguntes "¿cuánto cuesta esto?" Preguntate "¿cuánto nos cuesta NO tener esto?"**

```text
"No tener monitoreo:
  - 1 incidente no detectado × 2 horas de downtime × $X/hora de pérdida
  - 1 hora de debugging manual por semana × $Y/hora de salario
  - Costo anual: ~$Z

"Tener Datadog: $500/mes = $6,000/año
  → Si evita 1 incidente serio al año, se paga solo.
```

---

## 8. 🎤 En la entrevista — Cómo hablar de costos como Senior

📖 **In English:** When asked about costs in an interview, show that you understand the trade-off between technical excellence and business reality.

### 8.1 Qué evalúan realmente

| Señal | Lo que muestra |
| :------ | :--------------- |
| **Mencionás costos sin que te pregunten** | Pensás en el negocio, no solo en tecnología |
| **Das números concretos** | No decís "es caro", decís "cuesta ~$200/mes" |
| **Proponés alternativas de diferentes costos** | Entendés que hay opciones para cada presupuesto |
| **Mencionás costo operativo, no solo directo** | Entendés el costo real total |
| **Identificás trade-offs de costo vs calidad** | No sos "cost-cutting ciego" |

### 8.2 Frases para entrevistas

| Situación | Decí |
| :---------- | :----- |
| Te preguntan por una solución cara | "Lambda sería ~$50/mes, una VM ~$35/mes. Pero Lambda requiere menos operación — el costo real es similar." |
| Te preguntan cómo optimizar | "Primero mediría dónde está el gasto real. Sin datos, cualquier optimización es al azar." |
| Te preguntan por K8s vs VMs | "K8s tiene sentido si tenemos 5+ servicios. Para 2-3 servicios, Docker Compose en una VM es más barato y más simple." |
| Te preguntan por multi-cloud | "Solo si hay una razón de negocio fuerte. Multi-cloud duplica la complejidad operativa y el costo." |

### 8.3 Ejemplo completo

> **Entrevistador:** "Diseñá un scraper distribuido. ¿Cuánto cuesta?"

```text
Senior:

"Empecemos con las assumptions:
- 50 fuentes, cada una scrapeada cada 6 horas
- ~200 URLs/día, ~100 KB cada una
- Datos procesados: ~10 MB/día en DB

Componentes:

1. Compute: 2 VMs t3.medium (~$70/mes) o serverless si el workload es variable
2. DB: RDS SQL Server db.t3.medium (~$70/mes + storage ~$5/mes)
3. Cache: Redis t3.micro (~$15/mes) para rate limiting y caché de resultados
4. Storage: Objetos en S3 para HTML crudo (~$2/mes con compresión)
5. Network: Casi nada (ingress gratis, egress mínimo si los datos se consumen internamente)

Total estimado: ~$160-200/mes

Opciones de optimización:
- Si el scraper puede ser batch (no tiempo real): spot instances → ~$70/mes en vez de $160. Pero puedo perder instancias.
- Si la DB puede ser PostgreSQL en vez de SQL Server: ~$30/mes en vez de $70/mes. Pero perdemos features de SQL Server.

Trade-off: por $200/mes tenemos un scraper confiable con SQL Server.
Por $120/mes tenemos el mismo scraper pero con PostgreSQL y spot instances.
Recomiendo empezar con la opción completa y optimizar solo cuando el scraper
esté funcionando y midamos el uso real."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│            COST-AWARE ARCHITECTURE EN 30 SEGUNDOS             │
├──────────────────────────────────────────────────────────────┤
│ 1. Compute: ~$30-50/mes por VM, ~$70-100/mes por DB          │
│ 2. Storage: ~$0.02-0.08/GB/mes                               │
│ 3. Network: ingress gratis, egress ~$0.09/GB (el caro)      │
│ 4. Costo operativo ($ del equipo) > costo directo (cloud)    │
│ 5. Managed services > DIY cuando el equipo es chico           │
│ 6. Siempre mencioná costos en las decisiones técnicas        │
└──────────────────────────────────────────────────────────────┘
```

| Concepto | Una línea |
| :--------- | :---------- |
| **Costo directo** | La factura del cloud provider |
| **Costo operativo** | Tiempo del equipo en mantenerlo |
| **Costo de oportunidad** | Lo que NO hacés porque hacés esto |
| **FinOps** | Framework para que los equipos sean dueños de sus costos |
| **Optimización** | No ser barato. No gastar en lo que no agrega valor. |

---

*Compañero de teoría de System Design (12-system-design.md) y Operations & Security (15-operations-security.md). Un Senior diseña pensando en performance, escalabilidad, Y costo.*
