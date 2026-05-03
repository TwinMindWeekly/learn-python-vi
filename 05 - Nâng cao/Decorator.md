---
tags:
  - python
  - advanced
  - decorator
created: 2026-05-03
---

# 🎀 Decorator

[[MOC - Học Python|← Trang chủ]]

> [!info] Decorator là gì?
> Hàm **bao bọc** một hàm khác để **thêm hành vi** mà không sửa code gốc. Cú pháp: `@decorator`.

---

## 🎬 Decorator cơ bản

```python
def my_decorator(func):
    def wrapper():
        print("Trước")
        func()
        print("Sau")
    return wrapper

@my_decorator
def hello():
    print("Hello")

hello()
# Trước
# Hello
# Sau
```

`@my_decorator` tương đương `hello = my_decorator(hello)`.

---

## 📥 Decorator cho hàm có tham số

```python
import functools

def my_decorator(func):
    @functools.wraps(func)              # giữ tên & docstring gốc
    def wrapper(*args, **kwargs):
        print(f"Gọi {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Xong {func.__name__}")
        return result
    return wrapper

@my_decorator
def add(a, b):
    """Cộng 2 số."""
    return a + b

add(2, 3)        # 5
add.__name__     # 'add' (nhờ @functools.wraps)
```

> [!warning] Luôn dùng `@functools.wraps`
> Không có nó, `func.__name__`, `func.__doc__` bị mất.

---

## 🎁 Decorator có tham số

Cần thêm 1 cấp lồng.

```python
def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("Hi")

hello()  # In Hi 3 lần
```

---

## ⚡ Decorator phổ biến

### `@staticmethod`, `@classmethod`, `@property`

Đã quen thuộc — đều là decorator built-in.

### `@functools.lru_cache` — memoize

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)

fib(100)   # nhanh nhờ cache
```

### `@functools.cache` (Python 3.9+, không giới hạn size)

```python
from functools import cache

@cache
def expensive(x):
    ...
```

### Logging decorator

```python
import logging
import functools
import time

def log_call(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        logging.info(f"{func.__name__}({args}, {kwargs}) = {result} [{elapsed:.4f}s]")
        return result
    return wrapper
```

### Retry decorator

```python
def retry(times=3, delay=1):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exc = None
            for i in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exc = e
                    print(f"Retry {i+1}/{times}: {e}")
                    time.sleep(delay)
            raise last_exc
        return wrapper
    return decorator

@retry(times=3, delay=2)
def fetch_data():
    ...
```

### Timing decorator

```python
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__}: {time.perf_counter() - start:.4f}s")
        return result
    return wrapper
```

---

## 🔗 Lồng nhiều decorator

```python
@decorator_a    # áp dụng cuối
@decorator_b    # áp dụng giữa
@decorator_c    # áp dụng đầu (gần hàm nhất)
def func():
    pass

# = decorator_a(decorator_b(decorator_c(func)))
```

---

## 🎭 Class-based decorator

```python
class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"Lần gọi #{self.count}")
        return self.func(*args, **kwargs)

@CountCalls
def hello():
    print("Hi")

hello()   # Lần gọi #1, Hi
hello()   # Lần gọi #2, Hi
print(hello.count)  # 2
```

---

## 🎨 Decorator cho class

Áp dụng cho cả class.

```python
def add_repr(cls):
    def __repr__(self):
        attrs = ", ".join(f"{k}={v!r}" for k, v in self.__dict__.items())
        return f"{cls.__name__}({attrs})"
    cls.__repr__ = __repr__
    return cls

@add_repr
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

print(Point(3, 4))   # Point(x=3, y=4)
```

---

## 🌐 Web framework: Decorator routing

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Hello"

@app.route("/user/<id>")
def user(id):
    return f"User {id}"
```

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/items/{id}")
def read_item(id: int):
    return {"id": id}
```

---

## 💪 Bài tập

1. `@validate_args(int, int)` — kiểm tra type của arg.
2. `@authenticated` — check user đã login.
3. `@rate_limit(per_minute=10)` — giới hạn số lần gọi.
4. `@deprecated("dùng new_func")` — log warning.
5. `@cache_to_disk(path)` — cache kết quả ra file.

---

## 🔗 Liên kết

- [[Hàm - Function]]
- [[Generator]]
- [[Context Manager]]

#python #decorator
