---
tags:
  - python
  - oop
  - dataclass
created: 2026-05-03
---

# 🏷️ Dataclass

[[MOC - Học Python|← Trang chủ]]

> [!info] Dataclass là gì?
> Decorator `@dataclass` (Python 3.7+) tự sinh `__init__`, `__repr__`, `__eq__` cho class chứa data → giảm boilerplate.

---

## 🎬 Cú pháp

### Trước

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
```

### Với `@dataclass`

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(3, 4)
print(p)              # Point(x=3, y=4)
Point(1, 2) == Point(1, 2)  # True
```

---

## 🛠️ Tham số của `@dataclass`

```python
@dataclass(
    init=True,         # tự sinh __init__
    repr=True,         # tự sinh __repr__
    eq=True,           # tự sinh __eq__
    order=False,       # tự sinh <, <=, >, >= (cần eq=True)
    frozen=False,      # immutable
    slots=False,       # __slots__ (Python 3.10+)
    kw_only=False,     # tất cả là keyword-only (3.10+)
)
class Point:
    x: float
    y: float
```

---

## 🎯 Default value & field()

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    age: int = 0
    tags: list[str] = field(default_factory=list)  # ⚠️ list mutable
    metadata: dict = field(default_factory=dict)
    id: str = field(default_factory=lambda: f"u_{int(datetime.now().timestamp())}")
```

> [!warning] Đừng dùng `tags: list = []`
> Mọi instance sẽ chia sẻ cùng 1 list! Phải dùng `field(default_factory=list)`.

---

## 🔒 Frozen — Immutable

```python
@dataclass(frozen=True)
class Point:
    x: float
    y: float

p = Point(1, 2)
p.x = 10        # ❌ FrozenInstanceError

# Frozen + có thể làm key dict / phần tử set
s = {Point(1, 2), Point(3, 4)}
```

---

## ⚖️ Order — Comparison

```python
@dataclass(order=True)
class Person:
    age: int
    name: str

people = [Person(30, "An"), Person(25, "Bình"), Person(28, "Châu")]
sorted(people)
# Sort theo thứ tự field: age trước, rồi name
```

### Loại trừ field khỏi compare

```python
@dataclass(order=True)
class User:
    age: int
    name: str = field(compare=False)   # không tính vào ==, <
    id: str = field(compare=False, repr=False)
```

---

## 🎨 Post init

Logic chạy sau `__init__` tự sinh.

```python
@dataclass
class Rectangle:
    width: float
    height: float
    area: float = field(init=False)    # không phải tham số __init__

    def __post_init__(self):
        self.area = self.width * self.height

r = Rectangle(3, 4)
r.area     # 12.0
```

---

## 🚀 Slots (Python 3.10+)

```python
@dataclass(slots=True)
class Point:
    x: float
    y: float
```

→ Tiết kiệm memory, không thể thêm attribute mới.

---

## 🔄 Convert & Methods

```python
from dataclasses import asdict, astuple, replace

@dataclass
class Point:
    x: float
    y: float

p = Point(3, 4)

asdict(p)              # {'x': 3, 'y': 4}
astuple(p)             # (3, 4)

p2 = replace(p, x=10)  # Point(10, 4) — bản copy với thay đổi
```

---

## 🎁 Methods bình thường vẫn được

```python
@dataclass
class Circle:
    radius: float

    def area(self):
        return 3.14 * self.radius ** 2

    def __str__(self):     # override repr tự sinh
        return f"Circle r={self.radius}"
```

---

## 🆚 Pydantic (alternative)

Khi cần **validation runtime**, dùng [Pydantic](https://docs.pydantic.dev):

```python
from pydantic import BaseModel, Field, EmailStr

class User(BaseModel):
    name: str
    email: EmailStr
    age: int = Field(ge=0, le=150)

u = User(name="Nhân", email="nhan@example.com", age=25)
u = User(name="Nhân", email="invalid", age=-1)  # ❌ ValidationError
```

| | dataclass | Pydantic |
|---|---|---|
| Boilerplate | Ít | Ít |
| Validation runtime | ❌ (chỉ type hint) | ✅ |
| Performance | Nhanh | Chậm hơn |
| Use case | Internal data | API I/O, config |

---

## 💪 Bài tập

1. Dataclass `Book` với `title`, `author`, `year`. Sort danh sách book theo year.
2. Frozen dataclass `Coordinate` dùng làm key dict.
3. Dataclass `Order` với `items` (list), tự tính `total` qua `__post_init__`.
4. Dataclass `Config` đọc từ JSON.

---

## 🔗 Liên kết

- [[Class và Object]]
- [[Type Hints]]
- [[Magic Methods]]

#python #dataclass
