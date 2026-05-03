---
tags:
  - python
  - advanced
  - typing
created: 2026-05-03
---

# 📝 Type Hints

[[MOC - Học Python|← Trang chủ]]

> [!info] Type Hints là gì?
> Cú pháp gợi ý kiểu dữ liệu cho biến, tham số, return. Không bắt buộc runtime — giúp IDE, linter, đồng đội hiểu code.

---

## 🎬 Cơ bản

```python
def greet(name: str, age: int = 0) -> str:
    return f"{name} - {age}"

count: int = 0
names: list[str] = []
config: dict[str, int] = {"timeout": 30}
```

---

## 📋 Kiểu cơ bản

```python
x: int = 1
y: float = 1.5
s: str = "hello"
b: bool = True
n: None = None
```

---

## 📦 Collection (Python 3.9+)

```python
nums: list[int]
pairs: tuple[str, int]
fixed_tuple: tuple[int, str, float]      # 3 phần tử
any_tuple: tuple[int, ...]               # bất kỳ độ dài
mapping: dict[str, int]
unique: set[str]
queue: deque[int]
```

> [!info] Trước Python 3.9
> Phải dùng `typing.List`, `typing.Dict`...:
> ```python
> from typing import List, Dict
> nums: List[int]
> ```
> Sau 3.9, dùng built-in trực tiếp tốt hơn.

---

## 🎯 Optional & Union

### Optional (có thể là None)

```python
from typing import Optional

def find(uid: int) -> Optional[str]:    # str hoặc None
    ...

# Python 3.10+ (đẹp hơn)
def find(uid: int) -> str | None:
    ...
```

### Union (nhiều kiểu)

```python
from typing import Union

def parse(x: Union[int, str]) -> int:
    ...

# Python 3.10+
def parse(x: int | str) -> int:
    ...
```

---

## 🔧 Function

```python
from typing import Callable

# Hàm: nhận int, str → trả bool
validator: Callable[[int, str], bool]

def apply(func: Callable[[int], int], x: int) -> int:
    return func(x)

# Hàm không tham số
factory: Callable[[], dict]
```

---

## 🏷️ Any & TypeVar

```python
from typing import Any, TypeVar

# Any — tắt type check
def parse(data: Any) -> Any: ...

# Generic
T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

first([1, 2, 3])      # T = int
first(["a", "b"])     # T = str
```

---

## 🎨 Class & Generic

```python
from typing import Generic, TypeVar

T = TypeVar("T")

class Stack(Generic[T]):
    def __init__(self):
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()

s: Stack[int] = Stack()
s.push(1)
```

### Python 3.12+ syntax

```python
class Stack[T]:                   # generic shortcut
    def __init__(self):
        self._items: list[T] = []
```

---

## 📊 Literal & Enum

```python
from typing import Literal

def set_mode(mode: Literal["read", "write", "append"]) -> None:
    ...

set_mode("read")     # ✅
set_mode("xyz")      # ⚠️ mypy báo lỗi

# Enum
from enum import Enum

class Status(Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"

def update(s: Status) -> None: ...
```

---

## 🎭 TypedDict

Dict với schema cố định.

```python
from typing import TypedDict

class User(TypedDict):
    name: str
    age: int
    email: str

def process(u: User) -> None:
    print(u["name"])

u: User = {"name": "Nhân", "age": 25, "email": "a@b.com"}
```

### Optional fields

```python
class User(TypedDict, total=False):
    name: str
    age: int
```

---

## 🎁 Protocol — Structural typing

```python
from typing import Protocol

class HasArea(Protocol):
    def area(self) -> float: ...

class Circle:
    def area(self) -> float:
        return 3.14

def total(shapes: list[HasArea]) -> float:
    return sum(s.area() for s in shapes)

total([Circle()])    # ✅ — Circle có area(), không cần kế thừa
```

---

## 🆕 Self (Python 3.11+)

```python
from typing import Self

class Builder:
    def with_name(self, name: str) -> Self:
        self.name = name
        return self

    def with_age(self, age: int) -> Self:
        self.age = age
        return self
```

---

## 🌟 Final & Annotated

```python
from typing import Final, Annotated

PI: Final = 3.14159           # không cho gán lại
PI: Final[float] = 3.14159

# Annotated — metadata
UserId = Annotated[int, "Must be > 0"]

def get_user(uid: UserId) -> dict: ...
```

---

## ⚙️ Runtime check

Type hints **không** check runtime, nhưng dùng được:

```python
from typing import get_type_hints

def f(x: int, y: str) -> bool: ...

print(get_type_hints(f))
# {'x': <class 'int'>, 'y': <class 'str'>, 'return': <class 'bool'>}
```

Để check runtime, dùng [Pydantic](https://docs.pydantic.dev) hoặc [beartype](https://github.com/beartype/beartype).

---

## 🛠️ mypy — type checker

```bash
pip install mypy
mypy src/
```

### `pyproject.toml` mẫu

```toml
[tool.mypy]
python_version = "3.13"
strict = true
warn_unused_ignores = true
```

---

## ✅ Best Practices

- **Bắt đầu** bằng public API (function signature, dataclass).
- **Dần dần** thêm cho code internal.
- Dùng `mypy --strict` cho code mới.
- Tránh `Any` trừ khi cực kỳ cần thiết.
- Type hint giúp IDE → tận dụng autocomplete.

---

## 💪 Bài tập

1. Thêm type hints cho project có sẵn.
2. Dùng TypedDict mô tả response API.
3. Generic class `Repository[T]`.
4. Function callback với Callable.

---

## 🔗 Liên kết

- [[Hàm - Function]]
- [[Class và Object]]
- [[Dataclass]]
- [[Best Practices]]

#python #typing
