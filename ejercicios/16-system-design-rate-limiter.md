# ⏱️ Ejercicio 16 — Diseñar un Rate Limiter (System Design)

> **Nivel 2-3 | Semanas 13-16**
> **Temas:** Rate Limiting, Redis, System Design
> **Teoría relacionada:** `teoria/12-system-design.md` (secciones 7-8)

---

## 🎯 Objetivo


📖 **In English:** Design and implement a distributed rate limiter: 100 req/min per user, sliding window, Redis-backed, with rate limit headers.

Diseñar e implementar un **rate limiter distribuido** para una API de scraping: 100 requests/min por usuario.

## 📝 Consigna

### Parte 1: Diseño (30 min)

Diseñá un rate limiter para una API pública de scraping con estos requerimientos:

- 100 requests/min por API key
- 1000 requests/min por IP
- Burst permitido de hasta 20 requests en 1 segundo
- Distribuido (múltiples servidores)
- Baja latencia (< 5ms overhead)

```mermaid
graph LR
USER[Usuario] --> API1[API Server 1]
USER --> API2[API Server 2]
USER --> API3[API Server N]
API1 -->|check| REDIS[(Redis
Sliding Window)]
API2 -->|check| REDIS
API3 -->|check| REDIS
REDIS -->|under| ALLOW[✅ Allow]
REDIS -->|over| DENY[❌ 429]
```

Respondé:

1. ¿Qué algoritmo de rate limiting usás? (token bucket, leaky bucket, sliding window)
2. ¿Por qué ese y no otro?
3. ¿Dónde implementás el rate limiter? (middleware, API Gateway, Redis?)
4. ¿Cómo manejás la atomicidad en un entorno distribuido?
5. ¿Cómo devolvés el error al cliente? (429 + headers Retry-After, X-RateLimit-Remaining)

### Parte 2: Implementación

Escribí un rate limiter **Sliding Window Counter** en Python usando Redis.

```python
class SlidingWindowRateLimiter:
    def __init__(self, redis_client, max_requests: int, window_seconds: int):
        ...

    def allow(self, key: str) -> bool:
        # Debe retornar True si el request está permitido, False si excede el límite
        ...

    def remaining(self, key: str) -> int:
        # Debe retornar cuántos requests quedan en la ventana actual
        ...
```

**Requisitos:**

- Thread-safe
- Precisión de sliding window (no saltos en el borde de la ventana)
- Expiración automática de keys en Redis
- Headers: `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`

### Parte 3: Tests

Escribí tests que validen:

- [ ] 100 requests pasan, el 101 es rechazado
- [ ] Después de 1 minuto, el contador se resetea
- [ ] El burst de 20 requests en 1 segundo funciona
- [ ] Keys de usuarios diferentes no interfieren
- [ ] La key expira en Redis si el usuario no hace requests

## ✅ Criterios de aceptación

- [ ] Diseño documentado con trade-offs (por qué sliding window y no token bucket)
- [ ] Implementación funcional con Redis
- [ ] Tests pasan
- [ ] Devuelve headers HTTP correctos (Retry-After, X-RateLimit-*)
- [ ] Atomicidad garantizada (Lua script o Redis transaction)

## 💡 Ayuda

**Sliding Window Counter:**

```
split window in N sub-windows (ej: 6 sub-windows de 10s para una ventana de 60s)
current_count = sum(sub-windows en la ventana actual)
if current_count < max: allow + increment sub-window actual
else: reject
```

Para atomicidad en Redis:

```lua
-- Rate limiter Lua script
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local max = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)

if count < max then
    redis.call('ZADD', key, now, now)
    redis.call('EXPIRE', key, window)
    return 1
end
return 0
```

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

