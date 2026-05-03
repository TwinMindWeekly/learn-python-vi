---
tags:
  - python
  - oop
  - class
created: 2026-05-03
---

# 🎯 Class và Object

[[MOC - Học Python|← Trang chủ]]

> [!info] OOP là gì?
> Lập trình hướng đối tượng — mô hình hóa thực thể qua **class** (bản thiết kế) và **object** (thể hiện cụ thể).

---

## 🎬 Class cơ bản

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return f"Xin chào, tôi là {self.name}"

# Tạo object
p = Person("Nhân", 25)
print(p.name)        # Nhân
print(p.greet())     # Xin chào, tôi là Nhân
```

### Các khái niệm

- **Class**: bản thiết kế (`Person`)
- **Object/Instance**: thể hiện (`p`)
- **Attribute**: thuộc tính (`name`, `age`)
- **Method**: hành vi (`greet`)
- **`self`**: tham chiếu đến instance hiện tại
- **`__init__`**: constructor (khởi tạo)

---

## 📌 Class attribute vs Instance attribute

```python
class Dog:
    species = "Canis lupus"        # class attr (chung)

    def __init__(self, name):
        self.name = name           # instance attr (riêng)

dog1 = Dog("Bo")
dog2 = Dog("Lu")

print(dog1.species)   # Canis lupus
print(dog2.species)   # Canis lupus

Dog.species = "Dog"   # đổi class attr → ảnh hưởng tất cả

print(dog1.species)   # Dog
print(dog2.species)   # Dog
```

> [!warning] Bẫy class attr là mutable
> ```python
> class Bad:
>     items = []   # shared!
>     def add(self, x):
>         self.items.append(x)
> 
> a, b = Bad(), Bad()
> a.add(1)
> print(b.items)  # [1] — chia sẻ!
> ```
>
> Sửa: khởi tạo trong `__init__`:
> ```python
> def __init__(self):
>     self.items = []
> ```

---

## 🔧 Methods

### Instance method

```python
class Circle:
    def __init__(self, r):
        self.radius = r

    def area(self):                # nhận self
        return 3.14 * self.radius ** 2
```

### Class method

```python
class Person:
    count = 0

    def __init__(self, name):
        self.name = name
        Person.count += 1

    @classmethod
    def get_count(cls):           # nhận cls (class)
        return cls.count

    @classmethod
    def from_string(cls, s):
        name, age = s.split(",")
        return cls(name, int(age))

# Constructor thay thế
p = Person.from_string("Nhân,25")
```

### Static method

```python
class MathUtil:
    @staticmethod
    def add(a, b):                # không nhận self/cls
        return a + b

MathUtil.add(2, 3)
```

| | self | cls | Khi dùng |
|---|---|---|---|
| Instance method | ✅ | ❌ | Cần truy cập instance |
| Class method | ❌ | ✅ | Constructor thay thế, làm việc với class |
| Static method | ❌ | ❌ | Logic không cần class/instance |

---

## 🔒 Encapsulation (đóng gói)

Python không có `private` thật, dùng quy ước:

```python
class Account:
    def __init__(self, balance):
        self.balance = balance       # public
        self._account_id = 12345     # protected (quy ước)
        self.__pin = "1234"          # private (name mangling)

    def __secret(self):              # private method
        return self.__pin

acc = Account(1000)
acc.balance        # ✅
acc._account_id    # ⚠️ tránh dùng từ ngoài
acc.__pin          # ❌ AttributeError (đã mangled)
acc._Account__pin  # ✅ vẫn truy cập được
```

→ Chi tiết: [[Đóng gói - Encapsulation]]

---

## 🎨 Property (getter/setter Pythonic)

```python
class Person:
    def __init__(self, name, age):
        self._name = name
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Tuổi phải >= 0")
        self._age = value

    @property
    def is_adult(self):           # computed property
        return self._age >= 18

p = Person("Nhân", 25)
p.age              # 25 (gọi getter)
p.age = 26         # gọi setter, có validation
p.age = -1         # ❌ ValueError
p.is_adult         # True
```

---

## 🪞 `__str__` và `__repr__`

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):           # cho dev (debug)
        return f"Point({self.x}, {self.y})"

    def __str__(self):            # cho user
        return f"({self.x}, {self.y})"

p = Point(3, 4)
print(p)         # (3, 4)        — gọi __str__
print(repr(p))   # Point(3, 4)   — gọi __repr__
[p, p]           # [Point(3, 4), Point(3, 4)] — gọi __repr__
```

→ Chi tiết: [[Magic Methods]]

---

## 🏗️ Cấu trúc class chuẩn

```python
class User:
    """Tài khoản người dùng."""

    # 1. Class attributes / Constants
    DEFAULT_ROLE = "user"

    # 2. __init__
    def __init__(self, name, email, role=None):
        self.name = name
        self.email = email
        self.role = role or self.DEFAULT_ROLE

    # 3. Special methods
    def __repr__(self):
        return f"User({self.name!r})"

    def __eq__(self, other):
        return isinstance(other, User) and self.email == other.email

    # 4. Properties
    @property
    def display_name(self):
        return f"{self.name} <{self.email}>"

    # 5. Public methods
    def send_email(self, subject, body):
        ...

    # 6. Class/static methods
    @classmethod
    def from_dict(cls, d):
        return cls(d["name"], d["email"], d.get("role"))

    # 7. Private methods
    def _validate_email(self):
        ...
```

---

## 💪 Bài tập

1. Class `Rectangle` với `area()`, `perimeter()`, property `is_square`.
2. Class `BankAccount`: nạp/rút tiền, kiểm tra số dư < 0.
3. Class `Student` với điểm các môn, tính trung bình.
4. Class `Stack`/`Queue` cơ bản.

---

## 🔗 Liên kết

- [[Kế thừa - Inheritance]]
- [[Đa hình - Polymorphism]]
- [[Magic Methods]]
- [[Dataclass]]

#python #oop
