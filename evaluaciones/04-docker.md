# 📝 Evaluación 4 — Docker + Docker Compose

> **Temas:** Dockerfile multi-stage, Compose, healthchecks, volúmenes, redes, seguridad
> **Semana:** 4
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** Un contenedor Docker corriendo como root es aceptable si solo se ejecuta en desarrollo local.
V / F — Justificación:

**1.2** `CMD` se sobreescribe al ejecutar `docker run <imagen> <comando>`, pero `ENTRYPOINT` se mantiene.
V / F — Justificación:

**1.3** `HEALTHCHECK` en un Dockerfile reemplaza la necesidad de un livenessProbe en Kubernetes.
V / F — Justificación:

**1.4** Los volúmenes nombrados (named volumes) persisten datos entre reinicios del contenedor, pero no sobreviven a `docker compose down -v`.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es el propósito de un multi-stage build?

- a) Construir para múltiples arquitecturas (amd64, arm64)
- b) Separar el build environment del runtime para reducir tamaño de imagen
- c) Ejecutar múltiples servicios en un mismo Dockerfile
- d) Cachear mejor las capas de Docker

**2.2** ¿Qué hace `docker compose down`?

- a) Detiene y elimina los contenedores, redes, y volúmenes anónimos
- b) Solo detiene los contenedores
- c) Elimina las imágenes Docker
- d) Reinicia todos los servicios

**2.3** En Docker, ¿cómo limitás la memoria RAM de un contenedor?

- a) `docker run --memory-limit 256m`
- b) `docker run --memory 256m`
- c) `docker run --ram 256`
- d) `docker run --mem=256`

**2.4** ¿Cuándo usarías `depends_on` en Docker Compose?

- a) Para asegurar que un servicio espere a que otro esté "listo" (healthcheck pasado)
- b) Para asegurar que un servicio arranque después de otro (sin esperar healthcheck)
- c) Para que un servicio herede la configuración de otro
- d) Para pasar variables de entorno entre servicios

---

## 3. Escribir (35 pts)

**3.1 (15 pts)** Escribí un Dockerfile multi-stage para un scraper Python:

- Stage 1 (builder): instalar dependencias
- Stage 2 (runtime): imagen slim, user no-root, HEALTHCHECK

**3.2 (10 pts)** Escribí un `docker-compose.yml` con:

- Servicio `scraper` (usa el Dockerfile)
- Servicio `sqlserver` (imagen mcr.microsoft.com/mssql/server:2022-latest)
- Volumen para datos de SQL Server
- Red interna entre servicios

**3.3 (10 pts)** Explicá cómo harías debug de un contenedor que crashea al arrancar. Mencioná comandos concretos.

---

## 4. Pregunta conceptual (29 pts)

**"Explicá las diferencias entre: bind mount, named volume, y tmpfs en Docker. ¿Cuándo usarías cada uno para un scraper que necesita guardar HTML crudo, logs, y datos temporales?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Falso.** Incluso en desarrollo, root en container es inseguro. Si una dependencia es maliciosa o hay un bug, el atacante tiene acceso root. Siempre usar `USER` no-root.
**1.2:** **Verdadero.** CMD es el comando por defecto y se sobreescribe. ENTRYPOINT es el ejecutable y siempre se ejecuta. `ENTRYPOINT ["python"] CMD ["app.py"]` → `python app.py`. Si hacés `docker run imagen script.py` → `python script.py`.
**1.3:** **Falso.** HEALTHCHECK de Docker es a nivel de contenedor, livenessProbe es de K8s. No se reemplazan. En K8s se usa livenessProbe (que provee más opciones). HEALTHCHECK es útil fuera de K8s.
**1.4:** **Falso.** Los named volumes sobreviven a `docker compose down -v`. `docker compose down -v` elimina volúmenes anónimos, no named. Para eliminar named volumes hay que usar `docker volume rm`.

### 2. Multiple Choice

**2.1:** **b.** Multi-stage separa el build environment (con compiladores, pip cache) del runtime (solo lo necesario). Reduce tamaño de imagen drásticamente.
**2.2:** **a.** `docker compose down` detiene contenedores y elimina: contenedores, redes, y volúmenes anónimos (no named). Usá `docker compose down -v` para incluir volúmenes.
**2.3:** **b.** `docker run --memory 256m` (o --memory="256m"). También se puede en Docker Compose con `mem_limit: 256m`.
**2.4:** **b.** `depends_on` solo espera que el contenedor "arranque" (no que esté "listo"). Para esperar healthchecks, se necesita `depends_on` con `condition: service_healthy` (Compose v2+).

### 3. Dockerfile y Compose

**3.1:**

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.12-slim
RUN addgroup --system scraper && adduser --system --ingroup scraper scraper
USER scraper
WORKDIR /app
COPY --from=builder /root/.local /home/scraper/.local
COPY --chown=scraper:scraper src/ ./src/
ENV PATH=/home/scraper/.local/bin:$PATH
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import httpx; httpx.get('http://localhost:8000/health')"
CMD ["python", "src/scraper.py"]
```

**3.2:**

```yaml
version: '3.8'
services:
  scraper:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DB_CONN_STR=Server=sqlserver;Database=scraping;...
    depends_on:
      sqlserver:
        condition: service_healthy

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourPassword123!
    ports:
      - "1433:1433"
    volumes:
      - sqlserver_data:/var/opt/mssql
    healthcheck:
      test: /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "YourPassword123!" -C -Q "SELECT 1"
      interval: 10s
      retries: 10

volumes:
  sqlserver_data:
```

**3.3 Debug:**

- `docker logs <container>` — ver logs de salida/error
- `docker run -it --entrypoint sh <imagen>` — arrancar con shell en vez de CMD, explorar manualmente
- `docker inspect <container>` — ver configuración, mounts, health status

### 4. Conceptual

**Bind mount:** Directorio del host montado en el container. Útil para desarrollo (código fuente en host, se refleja en container). No recomendado para producción por seguridad.

**Named volume:** Volumen gestionado por Docker, persiste aunque el container se elimine. Ideal para datos de DB, HTML crudo de scrapers. Backup: `docker run --rm -v sqlserver_data:/data -v $(pwd):/backup alpine tar czf /backup/backup.tar.gz -C /data .`

**tmpfs:** Volumen en memoria RAM. Los datos se pierden al detener el container. Ideal para datos temporales, caché, archivos de proceso que no necesitan persistencia.

**Para scraper:**

- HTML crudo: named volume (persiste, se puede reprocesar)
- Logs: stdout (JSON a Loki/Grafana) o named volume si necesita logs locales
- Datos temporales (caché de requests): tmpfs (rápido, no persiste)

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Escribir | 35 | /35 |
| 4. Conceptual | 29 | /29 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: What is a multi-stage Docker build and why is it useful? Explain the difference between Docker Compose and Kubernetes. How do health checks work in containers?
