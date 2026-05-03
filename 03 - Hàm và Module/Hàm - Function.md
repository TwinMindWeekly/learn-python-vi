---
tags:
  - python
  - function
created: 2026-05-03
---

# 🔧 Hàm - Function

[[MOC - Học Python|← Trang chủ]]

---

## 🎬 Định nghĩa hàm

```python
def chao(ten):
    """Lời chào đơn giản."""
    return f"Xin chào, {ten}!"

print(chao("Nhân"))   # Xin chào, Nhân!
```

> [!info] Cú pháp
> ```python
> def ten_ham(tham_so) -> kieu_tra_ve:
>     """Docstring."""
>     thân_hàm
>     return giá_trị
> ```

---

## 📥 Tham số

### Positional & Keyword

```python
def info(ten, tuoi):
    print(f"{ten} - {tuoi}")

info("Nhân", 25)              # positional
info(ten="Nhân", tuoi=25)     # keyword
info(tuoi=25, ten="Nhân")     # đảo thứ tự — ok với keyword
```

### Default value

```python
def chao(ten, loi_chao="Xin chào"):
    return f"{loi_chao}, {ten}!"

chao("Nhân")                  # Xin chào, Nhân!
chao("Nhân", "Hi")            # Hi, Nhân!
```

> [!warning] Default phải là immutable!
> ```python
> def add(x, ds=[]):    # ❌ NGUY HIỂM
>     ds.append(x)
>     return ds
> 
> def add(x, ds=None):  # ✅
>     ds = ds or []
>     ds.append(x)
>     return ds
> ```

### *args và **kwargs

```python
def cong(*args):
    """Nhận số lượng arg bất kỳ."""
    return sum(args)

cong(1, 2, 3)        # 6
cong(1, 2, 3, 4, 5)  # 15

def info(**kwargs):
    """Nhận keyword args bất kỳ."""
    for k, v in kwargs.items():
        print(f"{k}: {v}")

info(name="Nhân", age=25, city="HN")
```

### Kết hợp đầy đủ

```python
def all_kinds(positional, /, normal, *args, kw_only, **kwargs):
    pass

# / : trước nó là positional-only (Python 3.8+)
# *args: variadic
# sau *args hoặc * : keyword-only
```

---

## 📤 Return

```python
# Trả 1 giá trị
def square(x):
    return x ** 2

# Trả nhiều giá trị (thực ra là tuple)
def stats(ds):
    return min(ds), max(ds), sum(ds) / len(ds)

mn, mx, avg = stats([1, 2, 3, 4, 5])

# Không return → None
def hello():
    print("hi")
result = hello()    # result = None
```

---

## 🌐 Scope (LEGB rule)

Python tìm biến theo thứ tự: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in.

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)        # local
    inner()
    print(x)            # enclosing

outer()
print(x)                # global
```

### `global` và `nonlocal`

```python
counter = 0

def increment():
    global counter      # cho phép sửa biến global
    counter += 1

def make_counter():
    count = 0
    def inc():
        nonlocal count  # sửa biến của hàm bao
        count += 1
        return count
    return inc

c = make_counter()
c()  # 1
c()  # 2
```

---

## 🎨 Type Hints

```python
def chia(a: float, b: float) -> float:
    return a / b

def filter_long(words: list[str], min_len: int = 3) -> list[str]:
    return [w for w in words if len(w) >= min_len]

# Optional & Union
from typing import Optional

def find_user(uid: int) -> Optional[dict]:  # có thể trả None
    ...

# Python 3.10+
def find_user(uid: int) -> dict | None:
    ...
```

→ Chi tiết: [[Type Hints]]

---

## 🪞 First-class function

Hàm là object → có thể truyền như tham số, trả về, lưu trong list...

```python
def square(x): return x ** 2
def cube(x): return x ** 3

ops = [square, cube]
for op in ops:
    print(op(3))         # 9, 27

# Truyền hàm
def apply(func, value):
    return func(value)

apply(square, 5)         # 25

# Dùng với map, filter
list(map(square, [1, 2, 3]))           # [1, 4, 9]
list(filter(lambda x: x > 0, [-1,1,2])) # [1, 2]
```

---

## 🎁 Closure

Hàm "nhớ" biến của scope bao quanh.

```python
def multiplier(n):
    def multiply(x):
        return x * n     # n từ enclosing scope
    return multiply

double = multiplier(2)
triple = multiplier(3)

double(5)    # 10
triple(5)    # 15
```

---

## 🔁 Recursion (đệ quy)

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

factorial(5)   # 120

def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

> [!warning] Cẩn thận với đệ quy
> - Python giới hạn ~1000 lần đệ quy
> - Đệ quy không tail-optimized
> - Nhiều bài toán nên dùng vòng lặp hoặc DP

---

## ⚡ Best Practices

```python
# ✅ Hàm làm 1 việc
def get_user(uid): ...
def save_user(user): ...

# ❌ Quá nhiều việc
def get_and_save_and_email_user(...):

# ✅ Tên rõ ràng (verb)
def calculate_total()
def is_valid_email()

# ✅ Tham số ít (≤4), nếu nhiều dùng dataclass
def create_user(name, email, age, role): ...

# Tốt hơn:
@dataclass
class UserInput:
    name: str
    email: str
    age: int
    role: str

def create_user(data: UserInput): ...

# ✅ Early return
def process(data):
    if not data:
        return None
    # main logic ở mức indent thấp
    ...
```

---

## 💪 Bài tập

1. Hàm tính giai thừa (cả đệ quy & vòng lặp).
2. Hàm kiểm tra số nguyên tố.
3. Hàm `compose(f, g)` trả về `f(g(x))`.
4. Hàm cache đơn giản dùng dict.

---

## 🔗 Liên kết

- [[Lambda Function]]
- [[Decorator]]
- [[Module và Package]]
- [[Type Hints]]

#python #function
