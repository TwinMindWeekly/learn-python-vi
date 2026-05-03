---
tags:
  - python
  - oop
  - dunder
created: 2026-05-03
---

# 🪄 Magic Methods (Dunder)

[[MOC - Học Python|← Trang chủ]]

> [!info] Magic methods
> Method có dạng `__name__`, được Python gọi tự động trong các tình huống đặc biệt. Còn gọi là **dunder** (double underscore).

---

## 🏗️ Khởi tạo & hủy

```python
class MyClass:
    def __new__(cls, *args, **kwargs):
        # Tạo instance — hiếm khi cần override
        return super().__new__(cls)

    def __init__(self, x):
        # Khởi tạo
        self.x = x

    def __del__(self):
        # Khi bị garbage collect — hiếm dùng
        print(f"Xóa {self.x}")
```

---

## 🪞 Biểu diễn chuỗi

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        # Cho debug, lý tưởng trả về str có thể eval lại
        return f"Point({self.x!r}, {self.y!r})"

    def __str__(self):
        # Cho user
        return f"({self.x}, {self.y})"

    def __format__(self, spec):
        if spec == "polar":
            r = (self.x**2 + self.y**2)**0.5
            return f"r={r:.2f}"
        return str(self)

p = Point(3, 4)
str(p)              # '(3, 4)'
repr(p)             # 'Point(3, 4)'
f"{p:polar}"        # 'r=5.00'
```

> [!tip] `__repr__` nên có
> Nếu chỉ định nghĩa 1 cái, hãy chọn `__repr__`. Khi không có `__str__`, Python sẽ dùng `__repr__`.

---

## ⚖️ So sánh

```python
class Money:
    def __init__(self, amount):
        self.amount = amount

    def __eq__(self, other):
        return isinstance(other, Money) and self.amount == other.amount

    def __lt__(self, other):
        return self.amount < other.amount

    def __le__(self, other):
        return self.amount <= other.amount

    def __hash__(self):                  # cần khi override __eq__ + dùng làm set/dict key
        return hash(self.amount)

# Có thể dùng functools.total_ordering để chỉ cần __eq__ + __lt__
from functools import total_ordering

@total_ordering
class Money2:
    def __init__(self, amount):
        self.amount = amount

    def __eq__(self, other):
        return self.amount == other.amount

    def __lt__(self, other):
        return self.amount < other.amount
    # >, >=, <= tự sinh
```

| Toán tử | Method |
|---|---|
| `==` | `__eq__` |
| `!=` | `__ne__` |
| `<` | `__lt__` |
| `>` | `__gt__` |
| `<=` | `__le__` |
| `>=` | `__ge__` |

---

## ➕ Toán học

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, o): return Vector(self.x + o.x, self.y + o.y)
    def __sub__(self, o): return Vector(self.x - o.x, self.y - o.y)
    def __mul__(self, n): return Vector(self.x * n, self.y * n)
    def __rmul__(self, n): return self.__mul__(n)   # 3 * v
    def __neg__(self): return Vector(-self.x, -self.y)
    def __abs__(self): return (self.x**2 + self.y**2) ** 0.5

v = Vector(3, 4)
v + Vector(1, 1)    # Vector(4, 5)
3 * v               # Vector(9, 12)
abs(v)              # 5.0
-v                  # Vector(-3, -4)
```

| Toán tử | Method |
|---|---|
| `+` | `__add__`, `__radd__`, `__iadd__` |
| `-` | `__sub__`, `__rsub__`, `__isub__` |
| `*` | `__mul__`, `__rmul__`, `__imul__` |
| `/` | `__truediv__` |
| `//` | `__floordiv__` |
| `%` | `__mod__` |
| `**` | `__pow__` |

---

## 📦 Container

```python
class Playlist:
    def __init__(self):
        self.songs = []

    def __len__(self):
        return len(self.songs)

    def __getitem__(self, i):
        return self.songs[i]

    def __setitem__(self, i, v):
        self.songs[i] = v

    def __delitem__(self, i):
        del self.songs[i]

    def __contains__(self, song):
        return song in self.songs

    def __iter__(self):
        return iter(self.songs)

p = Playlist()
p.songs = ["A", "B", "C"]

len(p)              # 3
p[0]                # A
"A" in p            # True
for s in p: print(s)
```

---

## 🎯 Callable

Cho phép gọi instance như hàm.

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, x):
        return x * self.factor

double = Multiplier(2)
double(5)          # 10
double(7)          # 14
```

---

## 🔧 Context Manager

```python
class FileManager:
    def __init__(self, path, mode):
        self.path = path
        self.mode = mode

    def __enter__(self):
        self.f = open(self.path, self.mode)
        return self.f

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.f.close()
        return False     # True nếu muốn nuốt exception

with FileManager("data.txt", "r") as f:
    print(f.read())
```

→ Chi tiết: [[Context Manager]]

---

## 🔄 Iterator

```python
class Counter:
    def __init__(self, limit):
        self.limit = limit
        self.i = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.i >= self.limit:
            raise StopIteration
        self.i += 1
        return self.i

for x in Counter(3):
    print(x)   # 1, 2, 3
```

→ Chi tiết: [[Iterator]]

---

## 📋 Bảng dunder thường dùng

| Method | Mô tả |
|---|---|
| `__init__` | Constructor |
| `__repr__` | Repr cho dev |
| `__str__` | Str cho user |
| `__len__` | `len()` |
| `__iter__` | `for ... in` |
| `__next__` | `next()` |
| `__getitem__` | `obj[i]` |
| `__contains__` | `in` |
| `__call__` | `obj()` |
| `__enter__/__exit__` | `with` |
| `__eq__/__lt__/...` | so sánh |
| `__add__/__mul__/...` | toán tử |
| `__hash__` | làm key dict / set |
| `__bool__` | `bool(obj)` |

---

## 💪 Bài tập

1. Class `Money` với cộng/trừ/so sánh.
2. Class `Matrix` với `+`, `*`, `__getitem__([i, j])`.
3. Class `Time` với `+`, `-` (giờ phút giây).
4. Class `Counter` callable đếm số lần được gọi.

---

## 🔗 Liên kết

- [[Class và Object]]
- [[Đa hình - Polymorphism]]
- [[Iterator]]
- [[Context Manager]]

#python #oop #dunder
