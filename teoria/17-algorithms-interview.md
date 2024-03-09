# 🧮 Algoritmos & Coding Interview

> Para Senior, la ronda de algoritmos no es "resolver o no". Es **cómo lo resolvés**. Trade-offs, edge cases, optimización, comunicación en voz alta.
>
> **Peso en entrevista:** 🔴🔴 Alta. Muchas empresas Senior tienen ronda de coding. No es negociable.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Qué cambia para Senior | No es solo resolver |
| 2 | Los patrones que tenés que dominar | Blind 75 categorizado |
| 3 | Arrays & Hashing | Two Sum, sliding window, prefix sum |
| 4 | Trees & Graphs | BFS, DFS, shortest path |
| 5 | Dynamic Programming | Patrones esenciales |
| 6 | System Design Coding | LRU Cache, Rate Limiter, Consistent Hashing |
| 7 | Cómo practicar | Plan de 24 semanas |
| 8 | En la entrevista | Comunicación en voz alta |

---

## 1. 🎯 Qué cambia para Senior

📖 **In English:** Senior algorithm interviews focus on communication, trade-offs, and optimization — not just correctness. Explain your thought process, discuss multiple approaches, analyze space/time complexity, and handle edge cases.


### La diferencia

```text
Mid-Level:
  Resuelve el problema. Está bien, pasa los tests.
  Si le preguntan "¿complejidad?" dice O(n).
  Fin.

Senior:
  Antes de codear, piensa en voz alta: "Hay 3 formas de resolver esto..."
  Mientras codea, menciona edge cases: "Si el array está vacío, si hay duplicados..."
  Después de resolver, optimiza: "Podríamos hacerlo O(1) en space si..."
  Además: "¿Cómo testearías esto? ¿Qué pasa en producción con millones de inputs?"
  Y cierra: "La solución es O(n) time, O(n) space. Alternativa: O(n log n) time, O(1) space.
  Para este caso, elijo la primera porque los datos son chicos y la claridad gana."
```

### La Senior checklist

- [ ] **Comunicación en voz alta** — pensás mientras codeás
- [ ] **Trade-offs** — mencionás alternativas y por qué elegiste esta
- [ ] **Edge cases** — array vacío, nulo, un elemento, duplicados, mayúsculas/minúsculas
- [ ] **Time/Space complexity** — calculás naturalmente, no esperás que te pregunten
- [ ] **Testing** — "Probaría con estos casos..."
- [ ] **Production readiness** — "En producción, esto necesitaría rate limiting, logging, caché..."

---

## 2. 📚 Los patrones que tenés que dominar

📖 **In English:** Master these patterns: two pointers, sliding window, binary search, BFS/DFS tree traversal, dynamic programming (memoization), backtracking, and graph algorithms (Dijkstra, union-find).


### Blind 75 — el set mínimo

| Categoría | Problemas | # |
|:----------|:----------|:-:|
| **Array & Hashing** | Two Sum, Contains Duplicate, Valid Anagram, Group Anagrams | 4 |
| **Two Pointers** | Valid Palindrome, 3Sum, Container With Most Water | 3 |
| **Sliding Window** | Best Time to Buy/Sell Stock, Longest Substring Without Repeating, Longest Repeating Character Replacement | 3 |
| **Stack** | Valid Parentheses, Min Stack, Evaluate Reverse Polish Notation | 3 |
| **Binary Search** | Binary Search, Search Rotated Array, Find Min in Rotated | 3 |
| **Linked List** | Reverse Linked List, Merge Two Lists, Detect Cycle | 3 |
| **Trees** | Invert Tree, Max Depth, Diameter, Balanced Tree, Same Tree | 5 |
| **Trees II** | Level Order, LCA, Serialize/Deserialize | 3 |
| **Graphs** | Clone Graph, Course Schedule, Number of Islands | 3 |
| **Graphs II** | Pacific Atlantic, Word Ladder | 2 |
| **DP** | Climbing Stairs, Coin Change, Longest Increasing Subsequence | 3 |
| **DP II** | 0/1 Knapsack, Word Break, House Robber, Longest Common Subsequence | 4 |
| **Intervals** | Merge Intervals, Insert Interval, Non-overlapping | 3 |
| **Heaps** | Top K Frequent, Kth Largest, Median from Data Stream | 3 |
| **Backtracking** | Subsets, Permutations, Combination Sum | 3 |
| **Graphs III** | Word Search, Number of Connected Components | 2 |
| **Design** | LRU Cache, Design HashMap | 2 |

---

## 3. 📊 Arrays & Hashing

📖 **In English:** Array techniques: two-pointer, sliding window, prefix sums, and in-place manipulation. Hashing provides O(1) lookups. Key patterns: frequency counting, hash set for duplicates, hash map for pair sums.


### Two Sum + variantes

```python
# Two Sum — el clásico
def two_sum(nums: list[int], target: int) -> list[int]:
    """
    Enfoque: hash map.
    Time: O(n), Space: O(n)
    Edge cases: nums vacío? -> return []; sin solución? -> return []
    """
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

**Qué un Senior dice mientras codea:**

> "Puedo hacerlo O(n²) con fuerza bruta, pero prefiero O(n) con hash map porque... (pausa) el problema se reduce a buscar un complemento, y los hash maps tienen lookup O(1). Edge cases: si el array tiene menos de 2 elementos, si hay múltiples soluciones (asumo que solo una), si el target es negativo... (los menciona). Space: O(n) por el hash map. Si el space fuera crítico, podría ordenar y usar two pointers O(1) space pero O(n log n) time."

### Sliding Window

```python
# Longest Substring Without Repeating Characters
def length_of_longest_substring(s: str) -> int:
    """
    Sliding window con set.
    Time: O(n), Space: O(min(n, charset_size))
    """
    char_set = set()
    left = 0
    max_len = 0

    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1
        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)

    return max_len
```

---

## 4. 🌳 Trees & Graphs

📖 **In English:** Tree traversal: inorder, preorder, postorder, level-order. Graph algorithms: DFS (recursive/stack), BFS (queue), Dijkstra (shortest path), union-find (connected components), topological sort (dependency resolution).


### BFS vs DFS — cuándo cada uno

| Problema | Algoritmo | Por qué |
|:---------|:----------|:--------|
| Find shortest path | **BFS** | BFS encuentra el camino más corto en grafos no ponderados |
| Find if path exists | **DFS** o BFS | Cualquier búsqueda alcanza |
| Topological sort | **DFS** (recursivo) | Post-order traversal |
| Tree serialization | **DFS** | Pre-order preserva estructura |
| Level-order traversal | **BFS** | Por definición: nivel por nivel |

```python
# Number of Islands — DFS
def num_islands(grid: list[list[str]]) -> int:
    """
    DFS para encontrar componentes conectados.
    Time: O(m*n), Space: O(m*n) worst case (recursion stack)
    Edge cases: grid vacía? -> 0; grid de 1x1? -> 0 o 1
    """
    if not grid:
        return 0

    def dfs(i: int, j: int) -> None:
        if i < 0 or i >= len(grid) or j < 0 or j >= len(grid[0]):
            return
        if grid[i][j] == "0":
            return
        grid[i][j] = "0"  # Mark visited
        dfs(i + 1, j)
        dfs(i - 1, j)
        dfs(i, j + 1)
        dfs(i, j - 1)

    count = 0
    for i in range(len(grid)):
        for j in range(len(grid[0])):
            if grid[i][j] == "1":
                dfs(i, j)
                count += 1
    return count
```

---

## 5. 🔢 Dynamic Programming

📖 **In English:** DP solves problems by breaking them into overlapping subproblems with optimal substructure. Approach: define state, find recurrence relation, implement bottom-up or top-down with memoization.


### Patrón: Decisiones con estados

```python
# House Robber — DP lineal
def rob(nums: list[int]) -> int:
    """
    DP: en cada casa, decidís si robás o no.
    Si robás: no podés robar la anterior.
    Time: O(n), Space: O(1)
    Edge cases: 0 casas -> 0; 1 casa -> nums[0]
    """
    prev, curr = 0, 0
    for num in nums:
        prev, curr = curr, max(curr, prev + num)
    return curr
```

### 0/1 Knapsack

```python
def knapsack(weights: list[int], values: list[int], capacity: int) -> int:
    """
    DP 2D: items x capacity.
    Time: O(n*C), Space: O(C) optimized
    """
    n = len(weights)
    dp = [0] * (capacity + 1)

    for i in range(n):
        for w in range(capacity, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])

    return dp[capacity]
```

---

## 6. 🏗️ System Design Coding

📖 **In English:** System design coding problems combine algorithms with distributed systems. Examples: design a rate limiter, implement consistent hashing, build a concurrent web crawler, design a distributed key-value store.


Estos problemas mezclan algoritmos con diseño de sistemas. Son los más comunes en Senior.

### LRU Cache

```python
class LRUCache:
    """
    Least Recently Used Cache.
    Get: O(1), Put: O(1)
    Data structure: Double linked list + hash map
    Edge cases: capacity = 0? (no debería); misma key actualizada?
    """

    class Node:
        def __init__(self, key=0, value=0):
            self.key = key
            self.value = value
            self.prev = None
            self.next = None

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> Node
        self.head = self.Node()  # dummy
        self.tail = self.Node()  # dummy
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: 'LRUCache.Node') -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_head(self, node: 'LRUCache.Node') -> None:
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_head(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.value = value
            self._remove(node)
            self._add_to_head(node)
        else:
            if len(self.cache) >= self.capacity:
                lru = self.tail.prev
                self._remove(lru)
                del self.cache[lru.key]
            node = self.Node(key, value)
            self.cache[key] = node
            self._add_to_head(node)
```

### Rate Limiter (Token Bucket)

```python
import time
import threading

class TokenBucket:
    """
    Token Bucket Rate Limiter.
    - Se agregan tokens a tasa constante (refill_rate)
    - Cada request consume un token
    - Máximo de tokens acumulables (capacity)
    Thread-safe.
    """

    def __init__(self, capacity: int, refill_rate: float):
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = capacity
        self.last_refill = time.time()
        self.lock = threading.Lock()

    def allow(self) -> bool:
        with self.lock:
            now = time.time()
            elapsed = now - self.last_refill
            self.tokens = min(self.capacity,
                             self.tokens + elapsed * self.refill_rate)
            self.last_refill = now

            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False
```

---

## 7. 🎯 Cómo practicar

📖 **In English:** Practice strategy: solve 1-2 problems daily (Blind 75 + company-specific). Focus on patterns, not memorization. Use a timer. Verbalize your approach before coding. Analyze time/space complexity after each solution.


### Plan de 24 semanas (30 min/día)

| Semana | Categoría | Problemas clave |
|:------:|:----------|:----------------|
| 1-2 | Arrays & Hashing | Two Sum, Group Anagrams, Top K Frequent |
| 3-4 | Two Pointers, Sliding Window | 3Sum, Longest Substring, Container Water |
| 5-6 | Stack, Binary Search | Valid Parentheses, Search Rotated Array |
| 7-8 | Linked List, Trees | Reverse LL, Invert Tree, Max Depth |
| 9-10 | Trees II, Graphs | Level Order, Number of Islands, Clone Graph |
| 11-12 | Graphs II, DP | Course Schedule, Climbing Stairs, Coin Change |
| 13-14 | DP II | 0/1 Knapsack, Word Break, House Robber |
| 15-16 | Intervals, Heaps | Merge Intervals, Top K, LRU Cache |
| 17-24 | Repaso + System Design Coding | Blind 75 + NeetCode 150 |

### Reglas

1. **30 min por problema.** Si no sale, mirá la solución, entendela, y reescribila de memoria al día siguiente.
2. **Comunicá en voz alta** mientras codeás. Grabate si es necesario.
3. **Calculá time/space complexity** después de cada solución.
4. **Mencioná edge cases** antes de codear.
5. **Rehacé los problemas** a la semana siguiente. Si no los recordás, no los aprendiste.

---

## 8. 🎤 En la entrevista

📖 **In English:** Interview strategy: clarify requirements, propose brute force first, optimize with trade-offs, write clean code with type hints, test with edge cases, and analyze complexity at the end.


### Lo que suma puntos

| ✅ Hacé esto | ❌ No hagas esto |
|:------------|:-----------------|
| Pensá en voz alta | Silencio mientras codeás |
| Preguntá sobre constraints antes de codear | Codear sin entender el problema |
| Mencioná edge cases explícitamente | Codear solo el caso feliz |
| Calculá time/space sin que te lo pidan | Resolver y esperar que pregunten |
| Ofrecé alternativas | Una sola solución sin trade-offs |
| "Probaría con estos casos: vacío, nulo, duplicados..." | Codear y esperar a que corran los tests |

### Template mental

```text
1. Entender: «Dejame confirmar: input es un array de enteros, output es...»
2. Constraints: «¿Puede estar vacío? ¿Hay negativos? ¿Cuán grande puede ser?»
3. Approach: «Puedo hacerlo con hash map (O(n)) o con fuerza bruta (O(n²)). Hash map es mejor asumiendo que no hay constraint de memoria.»
4. Code: [codeás mientras hablás]
5. Edge cases: «Si el array está vacío, return []. Si no hay solución, return False.»
6. Complexity: «O(n) time, O(n) space. Alternativa para O(1) space: ordenar y two pointers, O(n log n) time.»
7. Testing: «Probaría con: caso normal, array vacío, un elemento, duplicados...»
```

---

*Teoría complementaria al plan Senior. Los algoritmos se aprenden practicando, no leyendo. 30 min/día, todos los días.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| complexity | complejidad | time / space complexity (Big O) |
| recursion | recursión | recursive function call |
| memoization | memoización | caching recursive results |
| brute force | fuerza bruta | brute force approach |
| optimization | optimización | algorithm optimization |
| traversal | recorrido | tree / graph traversal |
| greedy | voraz | greedy algorithm strategy |
| dynamic programming | programación dinámica | DP with memoization |
