# 🏋️ Ejercicio 07 — Docker Compose: Scraper + SQL Server + Healthchecks

> **Nivel 1 | Semana 4**
> **Temas:** Docker multi-stage, Docker Compose, healthchecks, volumes, redes
> **Teoría relacionada:** `teoria/03-docker-k8s-argo.md` (secciones 2-4)

---

## 🎯 Objetivo


📖 **In English:** Create a Docker Compose stack with a scraper service, a SQL Server database, and monitoring. Configure networks, volumes, and health checks.

Dockerizar el scraper async del ejercicio 05 y componerlo con SQL Server, configurando healthchecks, volúmenes para logs, y una red interna.

## 📝 Consigna

### 1. Dockerfile multi-stage

Creá un `Dockerfile` que:

- Use **multi-stage build**: builder con gcc + pip install, producción con python:3.12-slim
- No ejecute como root
- Exponga el puerto 8000 para healthchecks
- Pese menos de 300MB

```dockerfile
# === BUILDER ===
FROM python:3.12-slim AS builder
# Instalar dependencias de compilación si hicieran falta
# ...
COPY requirements.txt .
# ...

# === PRODUCCIÓN ===
FROM python:3.12-slim
# ...
```

### 2. docker-compose.yml

Componé los servicios:

```yaml
services:
  scraper-api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    depends_on:
      sqlserver:
        condition: service_healthy
    env_file:
      - .env
    volumes:
      - scraper-logs:/app/logs        # named volume
      - scraper-html:/app/html_raw    # named volume
    healthcheck:
      # GET /health → debe responder 200
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s
    restart: unless-stopped

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=${SA_PASSWORD}
    volumes:
      - sqlserver-data:/var/opt/mssql
    healthcheck:
      # sqlcmd para verificar que SQL Server responde
      test: ...
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s

volumes:
  scraper-logs:
  scraper-html:
  sqlserver-data:
```

### 3. .dockerignore

Creá un `.dockerignore` óptimo que excluya `__pycache__`, `.env`, `.git`, `venv/`, `tests/`, `*.md`.

### 4. Script de inicialización de DB

Creá un script `init.sql` que se ejecute al arrancar SQL Server:

```sql
-- init.sql: crear base de datos y tablas
CREATE DATABASE scraping;
GO
USE scraping;
GO
CREATE TABLE jobs (
    id VARCHAR(36) PRIMARY KEY,
    url VARCHAR(2048) NOT NULL,
    fuente VARCHAR(100) NOT NULL,
    status VARCHAR(20) DEFAULT 'PENDING',
    created_at DATETIME2 DEFAULT GETDATE()
);
GO
```

### 5. Verificación

- `docker compose up` debe levantar ambos servicios sin errores
- `docker compose ps` debe mostrar ambos como `healthy`
- `curl localhost:8000/health` debe responder 200
- `docker compose down -v` debe limpiar los volumes

## ✅ Criterios de aceptación

- [ ] `docker build -t scraper-api .` produce una imagen < 300MB
- [ ] `docker compose up` levanta scraper-api y sqlserver
- [ ] Ambos servicios aparecen como `healthy` en `docker compose ps`
- [ ] El scraper se conecta a SQL Server usando el nombre del servicio
- [ ] `docker compose down -v` limpia todo sin dejar containers colgados

## 💡 Ayuda

- Para el healthcheck de SQL Server: `/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "${SA_PASSWORD}" -C -Q "SELECT 1"`
- La conexión desde el scraper a SQL Server usa `sqlserver` como host (nombre del servicio en Compose)
- Usá `docker compose logs -f` para debuggear
- Las imágenes multi-stage reducen de ~1GB a < 300MB

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

