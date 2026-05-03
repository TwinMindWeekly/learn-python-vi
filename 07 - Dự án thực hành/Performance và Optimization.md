---
tags:
  - python
  - performance
  - optimization
created: 2026-05-03
---

# ⚡ Performance và Optimization

[[MOC - Học Python|← Trang chủ]]

> [!tip] Quy tắc số 1
> **Đo trước, tối ưu sau.** "Premature optimization is the root of all evil" — Donald Knuth.

---

## 📏 Đo lường

### `time.perf_counter`

```python
import time

start = time.perf_counter()
expensive_operation()
elapsed = time.perf_counter() - start
print(f"{elapsed:.4f}s")
```

### `timeit` — micro-benchmark

```python
import timeit

# So sánh 2 cách
t1 = timeit.timeit("[x**2 for x in range(100)]", number=10000)
t2 = timeit.timeit("list(map(lambda x: x**2, range(100)))", number=10000)
```

### `cProfile`

```bash
python -m cProfile -s cumulative myscript.py
```

→ Chi tiết: [[Debugging]]

---

## 🚀 Tối ưu cú pháp

### Built-in tốt hơn loop

```python
# ❌ Slow
total = 0
for x in nums:
    total += x

# ✅ Fast
total = sum(nums)
```

### Comprehension > map/filter

```python
# Thường nhanh hơn và rõ ràng hơn
[x**2 for x in nums]
```

### Generator cho dữ liệu lớn

```python
# ❌ Load hết RAM
sum([x**2 for x in range(10**8)])

# ✅ Lazy
sum(x**2 for x in range(10**8))
```

### Set/Dict cho lookup

```python
# ❌ O(n) per lookup
allowed_list = ["a", "b", "c"]
if x in allowed_list: ...

# ✅ O(1) per lookup
allowed_set = {"a", "b", "c"}
if x in allowed_set: ...
```

### join() thay vì +=

```python
# ❌ O(n²)
result = ""
for s in strings:
    result += s

# ✅ O(n)
result = "".join(strings)
```

### Local variable nhanh hơn global

```python
# Trong hot loop
def fast():
    local_func = some_global_function   # cache reference
    for _ in range(1_000_000):
        local_func()
```

---

## 💾 Memory

### `__slots__`

Class nhiều instance:

```python
class Point:
    __slots__ = ("x", "y")    # tiết kiệm memory ~50%
    def __init__(self, x, y):
        self.x, self.y = x, y
```

### Generator vs list

```python
# Memory hog
data = [x**2 for x in range(10**7)]   # ~80MB

# Lazy
data = (x**2 for x in range(10**7))   # vài byte
```

### `array` module cho số

```python
import array
a = array.array("i", [1, 2, 3, 4])    # nhỏ hơn list[int]
```

### NumPy cho mảng số học

```python
# Pure Python list
lst = [x**2 for x in range(10**6)]    # ~40MB

# NumPy
import numpy as np
arr = np.arange(10**6) ** 2           # ~8MB, nhanh hơn 100x
```

→ [[NumPy]]

---

## 🔄 Caching

### `functools.lru_cache`

```python
from functools import lru_cache, cache

@cache                              # Python 3.9+
def expensive(x):
    return slow_calculation(x)

@lru_cache(maxsize=128)             # giới hạn cache
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

### Cache to disk

```python
from joblib import Memory

memory = Memory("./cache", verbose=0)

@memory.cache
def expensive_io():
    ...
```

---

## 🧵 Concurrency

### I/O-bound: `asyncio` hoặc threading

```python
# Async
import asyncio
import httpx

async def fetch_all(urls):
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*[client.get(u) for u in urls])
```

→ [[Async và Await]]

### CPU-bound: multiprocessing

```python
from multiprocessing import Pool

def heavy_calculation(x):
    return x ** 1000

if __name__ == "__main__":
    with Pool(4) as p:
        results = p.map(heavy_calculation, range(100))
```

### concurrent.futures

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# I/O-bound
with ThreadPoolExecutor(max_workers=10) as ex:
    results = list(ex.map(fetch_url, urls))

# CPU-bound
with ProcessPoolExecutor(max_workers=4) as ex:
    results = list(ex.map(heavy_calc, data))
```

> [!info] GIL (Global Interpreter Lock)
> Python (CPython) không thể chạy bytecode song song trên nhiều thread.
> - I/O-bound: thread vẫn nhanh (chờ I/O thì giải phóng GIL)
> - CPU-bound: phải dùng `multiprocessing` hoặc C extension

---

## 🔧 C extension

Khi Python pure không đủ:

- **NumPy** — số học
- **Pandas** — data
- **Cython** — biên dịch Python sang C
- **Numba** — JIT compile với decorator
- **PyO3** — viết module bằng Rust

### Numba example

```bash
pip install numba
```

```python
from numba import jit

@jit(nopython=True)
def fast_sum(arr):
    total = 0
    for x in arr:
        total += x
    return total

# Lần đầu chậm (compile), sau đó nhanh như C
```

---

## 📊 Database & I/O

### Bulk operations

```python
# ❌ Slow
for record in records:
    cursor.execute("INSERT...", record)

# ✅ Fast
cursor.executemany("INSERT...", records)

# ✅ Faster
cursor.copy_from(io.StringIO(csv_data), "table_name")
```

### Connection pool

```python
# Tái sử dụng connection
from sqlalchemy import create_engine
engine = create_engine(url, pool_size=10, max_overflow=20)
```

### Async I/O

```python
# aiofiles cho file
# asyncpg cho PostgreSQL
# motor cho MongoDB
```

---

## 🎯 Common Pitfalls

### 1. List concat trong loop

```python
# ❌
result = []
for chunk in data_chunks:
    result += process(chunk)        # tạo list mới mỗi lần

# ✅
result = []
for chunk in data_chunks:
    result.extend(process(chunk))
```

### 2. Lookup attribute trong loop

```python
# ❌
for x in big_list:
    obj.method(x)

# ✅
m = obj.method
for x in big_list:
    m(x)
```

### 3. Tạo regex trong loop

```python
# ❌
for line in lines:
    if re.search(r"pattern", line):

# ✅
pattern = re.compile(r"pattern")
for line in lines:
    if pattern.search(line):
```

### 4. Khởi tạo lớn trong hot path

```python
# ❌ tạo dict mỗi lần gọi
def process(x):
    mapping = {"a": 1, "b": 2, ...}
    return mapping.get(x)

# ✅
_MAPPING = {"a": 1, "b": 2, ...}
def process(x):
    return _MAPPING.get(x)
```

---

## 🛠️ Tools

| Tool | Mục đích |
|---|---|
| `cProfile` | Function-level profile |
| `line_profiler` | Line-by-line |
| `memory_profiler` | Memory usage |
| `py-spy` | Sampling profiler (no overhead) |
| `pyinstrument` | Statistical profiler |
| `scalene` | CPU + memory + GPU |

```bash
pip install scalene
scalene myscript.py
```

---

## 🎯 Quy trình tối ưu

1. **Make it work** — code đúng trước
2. **Make it right** — code clean, có test
3. **Make it fast** — chỉ khi cần thiết

```
Đo (profile) → Xác định bottleneck → Tối ưu phần đó → Đo lại
```

> [!tip] 80/20 Rule
> 80% thời gian thường nằm ở 20% code. Tối ưu phần 20% đó, đừng micro-optimize hết mọi nơi.

---

## 💪 Bài tập

1. Profile script chậm, tìm bottleneck.
2. Refactor list lookup → set lookup.
3. Async hóa script crawl 100 URL.
4. Tối ưu data pipeline với generator.
5. Memoize hàm đệ quy.

---

## 🔗 Liên kết

- [[Generator]]
- [[Async và Await]]
- [[NumPy]]
- [[Debugging]]
- [[Best Practices]]

#python #performance
