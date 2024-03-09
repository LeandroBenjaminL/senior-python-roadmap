# 💰 Ejercicio: Cost Estimation — ¿Cuánto sale correr esto?

> **Tipo:** Estimación de Costos
> **Duración estimada:** 20-30 minutos
> **Objetivo:** Estimar el costo de infraestructura de un sistema

---

## 📋 Consigna

Te piden estimar el costo mensual de un scrader distribuido con las siguientes características:

### Requerimientos

- **50 fuentes**, cada una scrapeada cada 6 horas
- **~200 URLs/día**, ~100 KB de HTML por URL
- **Datos procesados:** ~10 MB/día en DB (SQL Server)
- **Dashboard web** para visualizar datos (accesible internamente, ~50 usuarios/día)
- **API REST** para consultar datos scrapeados (~100 req/día)
- **Alertas** cuando un scraper falla o cuando se detectan cambios estructurales

### Stack elegido

- **Scraper:** Python + Playwright, deployado como K8s CronJobs
- **DB:** SQL Server en Azure (Managed Instance o VM)
- **Cache:** Redis
- **Dashboard:** Grafana (gratuito)
- **API:** FastAPI en Kubernetes
- **Monitoreo:** Prometheus + Grafana Loki
- **Cloud:** Azure (o AWS, elegí el que conozcas)

### Tu tarea

1. Estimá el costo mensual de cada componente
2. Estimá el costo total mensual
3. Proponé al menos 2 optimizaciones de costo (y cuánto ahorra cada una)
4. Indicá cuál es tu confianza en cada estimación (baja/media/alta)

---

## 📝 Formato de respuesta

```text
## 1. Estimación por componente

### Compute — Scraper (K8s)
- N nodos: [cantidad], tipo: [tamaño]
- Costo por nodo: ~$X/mes
- Total compute: ~$X/mes
- Confianza: media/alta/baja (por qué)

### Compute — API
...

### DB
...

### Cache
...

### Storage
...

### Network
...

### Monitoreo
...

## 2. Total estimado
~$X/mes (con buffer de 50%: ~$Y/mes)

## 3. Optimizaciones
1. [Optimización 1] → ahorro ~$X/mes
2. [Optimización 2] → ahorro ~$X/mes
```

---

## 🧠 Resolución de ejemplo

<details>
<summary>📋 Ver estimación de ejemplo</summary>

**Asumo Azure** para la estimación.

| Componente | Config | Costo/mes |
| :----------- | :------- | :---------- |
| **AKS cluster** | 2 nodos Standard_B2s (2 vCPU, 4 GB) | ~$140 |
| **SQL Server** | Azure SQL Managed Instance, 2 vCore, 32 GB | ~$400 |
| **Redis Cache** | Basic tier, 1 GB | ~$55 |
| **Azure Storage** | 300 GB (HTML crudo + backups) | ~$7 |
| **Load Balancer** | 1 standard | ~$20 |
| **Container Registry** | 1 premium | ~$15 |
| **Bandwidth (egress)** | 50 GB/mes | ~$5 |
| **Total** | | **~$642/mes** |
| **Con buffer 50%** | | **~$960/mes** |

### Optimizaciones

1. **SQL Server → PostgreSQL en VM** (ahorro ~$300/mes)
   - Usar PostgreSQL en VM auto-gestionada en vez de Managed Instance
   - Ahorro: ~$400 → ~$100/mes
   - Riesgo: más mantenimiento operativo
   - Recomendado para equipo que conoce PostgreSQL

2. **Spot instances para workers** (ahorro ~$70/mes)
   - Los workers de scraping son batch — toleran interrupciones
   - Ahorro: ~60-80% del costo de nodos AKS
   - Riesgo: si no hay spot disponibles, los jobs se atrasan
   - Recomendado si el scraper no es time-critical

3. **Reducir tier de SQL Server** (ahorro ~$200/mes)
   - Si el volumen actual es ~10 MB/día, un tier más bajo (1 vCore) es suficiente
   - Ahorro: ~$400 → ~$200/mes
   - Riesgo: si crece, hay que migrar
   - Recomendado: monitorear y escalar cuando sea necesario

### Con optimizaciones: ~$390/mes

</details>

---

*Este ejercicio complementa la teoría de Cost-Aware Architecture.*
