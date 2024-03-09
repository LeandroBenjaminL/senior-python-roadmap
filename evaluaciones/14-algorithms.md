# 📝 Evaluación 7 — Algoritmos & Coding

> **Temas:** Arrays, Hashing, Two Pointers, Trees, Graphs, LRU Cache, Time/Space Complexity
> **Semana:** 21-22
> **Tiempo:** 45 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes. **Comunicación en voz alta obligatoria** (grabate).

---

## Instrucciones

- **45 minutos** exactos con timer
- **Grabate** mientras resolvés (comunicación en voz alta)
- Sin ayuda externa
- Escribí código en Python (o el lenguaje que uses en entrevistas)

---

## 1. Warm-up: Time/Space Complexity (12 pts — 3 pts c/u)

Decí la complejidad temporal y espacial de cada fragmento:

**1.1**

```python
def fn(arr):
    for i in range(len(arr)):
        for j in range(len(arr)):
            print(arr[i] + arr[j])
```

Time: ___, Space:___

**1.2**

```python
def fn(n):
    if n <= 1:
        return n
    return fn(n - 1) + fn(n - 2)
```

Time: ___, Space:___

**1.3**

```python
def fn(arr):
    result = {}
    for item in arr:
        result[item] = result.get(item, 0) + 1
    return result
```

Time: ___, Space:___

**1.4**

```python
def fn(arr):
    for i in range(len(arr)):
        for j in range(i, len(arr)):
            print(arr[i], arr[j])
```

Time: ___, Space:___

---

## 2. Two Sum Problem (20 pts)

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    """
    Dado un array de enteros `nums` y un `target`,
    devolvé los índices de los dos números que suman target.
    Asumí exactamente una solución.
    No podés usar el mismo elemento dos veces.
    """
```

**Requisitos Senior:**

- [ ] Comunicación en voz alta mientras codeás
- [ ] Mencionás 2 approaches (brute force O(n²) vs hash map O(n))
- [ ] Evaluás trade-offs (time vs space)
- [ ] Edge cases mencionados
- [ ] Time/space complexity al final
- [ ] Tests que correrías

**Puntaje:** Código correcto: 10 pts | Trade-offs y comunicación: 5 pts | Edge cases: 5 pts

---

## 3. Valid Parentheses (20 pts)

```python
def is_valid(s: str) -> bool:
    """
    Dado un string con '(', ')', '{', '}', '[', ']',
    determiná si es válido (todos abren y cierran correctamente).
    Ej: "()[]{}" → True, "([)]" → False
    """
```

**Requisitos Senior:**

- [ ] Stack approach explicado
- [ ] Hash map de pares (opening → closing)
- [ ] Edge cases: string vacío, un solo char, orden incorrecto
- [ ] Time/space complexity

---

## 4. Invert Binary Tree (16 pts)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def invert_tree(root: TreeNode | None) -> TreeNode | None:
    """
    Invertí un árbol binario (intercambiá left y right recursivamente).
    """
```

**Requisitos Senior:**

- [ ] Recursivo (DFS) mencionado y por qué
- [ ] Versión iterativa (BFS/stack) mencionada como alternativa
- [ ] Edge case: root None
- [ ] Time/space complexity (O(n) time, O(h) space para recursivo)

---

## 5. LRU Cache (20 pts)

```python
class LRUCache:
    """
    Implementá un LRU Cache con get() y put() en O(1).

    get(key): devuelve el valor o -1 si no existe
    put(key, value): inserta o actualiza. Si alcanzó capacidad,
                     elimina el menos recientemente usado.
    """
    def __init__(self, capacity: int): ...
    def get(self, key: int) -> int: ...
    def put(self, key: int, value: int) -> None: ...
```

**Requisitos Senior:**

- [ ] Explicás la estructura (doubly linked list + hash map)
- [ ] Por qué O(1) en get y put
- [ ] Edge cases: capacity=0, misma key actualizada, get de key inexistente
- [ ] Alternativa: OrderedDict mencionada (pero por qué no la usás en entrevista)
- [ ] Time/space complexity

---

## 6. Number of Islands (12 pts)

```python
def num_islands(grid: list[list[str]]) -> int:
    """
    Dada una grid de '1's (tierra) y '0's (agua),
    contá el número de islas (conexiones en 4 direcciones).
    """
```

**Requisitos Senior:**

- [ ] BFS vs DFS: ¿cuál elegís y por qué?
- [ ] ¿Modificás la grid original? (mark visited)
- [ ] Edge cases: grid vacía, 1x1, toda agua, toda tierra
- [ ] Time/space complexity O(m*n)

---

## 7. Clave de respuestas

### 1. Complexity

1.1: O(n²) time, O(1) space — nested loops sobre el array
1.2: O(2ⁿ) time, O(n) space — Fibonacci recursivo (árbol binario de llamadas, profundidad n)
1.3: O(n) time, O(n) space — un loop + hash map
1.4: O(n²) time, O(1) space — nested loop con j=i, pero sigue siendo O(n²/2) = O(n²)

### 2. Two Sum

```python
def two_sum(nums, target):
    # Hash map approach: O(n) time, O(n) space
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []  # No debería pasar según enunciado
```

Trade-off: Hash map gasta O(n) space pero es O(n) time. Brute force O(1) space pero O(n²) time.

### 3. Valid Parentheses

```python
def is_valid(s):
    stack = []
    pairs = {')': '(', '}': '{', ']': '['}
    for char in s:
        if char in pairs:  # closing bracket
            if not stack or stack[-1] != pairs[char]:
                return False
            stack.pop()
        else:  # opening bracket
            stack.append(char)
    return len(stack) == 0
```

O(n) time, O(n) space.

### 4. Invert Tree

```python
def invert_tree(root):
    if not root:
        return None
    root.left, root.right = root.right, root.left
    invert_tree(root.left)
    invert_tree(root.right)
    return root
```

O(n) time, O(h) space (h = height, recursion stack).

### 5. LRU Cache

```python
class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = {}          # key -> Node
        self.head = Node()       # dummy
        self.tail = Node()       # dummy
        self.head.next = self.tail
        self.tail.prev = self.head

    def get(self, key):
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add(node)
        return node.val

    def put(self, key, value):
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self.cache[key] = node
        self._add(node)
        if len(self.cache) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add(self, node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
```

### 6. Number of Islands

```python
def num_islands(grid):
    if not grid:
        return 0
    count = 0
    for i in range(len(grid)):
        for j in range(len(grid[0])):
            if grid[i][j] == '1':
                dfs(grid, i, j)
                count += 1
    return count

def dfs(grid, i, j):
    if i < 0 or i >= len(grid) or j < 0 or j >= len(grid[0]):
        return
    if grid[i][j] != '1':
        return
    grid[i][j] = '0'
    dfs(grid, i+1, j)
    dfs(grid, i-1, j)
    dfs(grid, i, j+1)
    dfs(grid, i, j-1)
```

O(m*n) time, O(m*n) worst case space (recursion). Preferí DFS sobre BFS porque es más simple de implementar recursivamente y no necesito una cola explícita.

---

## 📊 Auto-evaluación

| Problema | Puntos | Tu puntaje | Comunicación (✅/🟡/❌) |
|:---------|:------:|:----------:|:---------------------:|
| 1. Complexity | 12 | /12 | — |
| 2. Two Sum | 20 | /20 | ☐ |
| 3. Valid Parentheses | 20 | /20 | ☐ |
| 4. Invert Tree | 16 | /16 | ☐ |
| 5. LRU Cache | 20 | /20 | ☐ |
| 6. Number of Islands | 12 | /12 | ☐ |
| **Total** | **100** | **/100** | |

---

---

## 🇬🇧 English Section

Answer in English: Explain the difference between BFS and DFS tree traversal. When would you use dynamic programming? Analyze the time complexity of your solution.
