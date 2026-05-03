---
tags:
  - python
  - oop
  - inheritance
created: 2026-05-03
---

# 🧬 Kế thừa - Inheritance

[[MOC - Học Python|← Trang chủ]]

> [!info] Kế thừa là gì?
> Class con (subclass) **kế thừa** thuộc tính & method từ class cha (parent), có thể **mở rộng** hoặc **ghi đè**.

---

## 🎬 Kế thừa cơ bản

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "Some sound"

class Dog(Animal):           # kế thừa từ Animal
    def speak(self):         # override
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

dog = Dog("Bo")
print(dog.name, dog.speak())  # Bo Woof!
```

---

## 🔝 super() — gọi method của cha

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)        # gọi Animal.__init__
        self.breed = breed

    def __repr__(self):
        return f"Dog({self.name}, {self.breed})"

dog = Dog("Bo", "Labrador")
```

---

## 🔍 isinstance() vs type()

```python
dog = Dog("Bo", "Lab")

isinstance(dog, Dog)      # True
isinstance(dog, Animal)   # True (kế thừa)
type(dog) is Dog          # True
type(dog) is Animal       # False

issubclass(Dog, Animal)   # True
```

> [!tip] Khi nào dùng `isinstance` vs `type`?
> Dùng `isinstance` (hỗ trợ kế thừa). Chỉ dùng `type` khi cần kiểm tra **chính xác** một class.

---

## 🎭 Đa kế thừa (Multiple Inheritance)

```python
class Flyer:
    def fly(self):
        return "Flying"

class Swimmer:
    def swim(self):
        return "Swimming"

class Duck(Flyer, Swimmer):
    pass

d = Duck()
d.fly()    # Flying
d.swim()   # Swimming
```

### MRO (Method Resolution Order)

```python
print(Duck.__mro__)
# (<class 'Duck'>, <class 'Flyer'>, <class 'Swimmer'>, <class 'object'>)
```

Python dùng thuật toán **C3 linearization** để xác định thứ tự tìm method.

```python
class A:
    def hello(self): print("A")

class B(A):
    def hello(self): print("B")

class C(A):
    def hello(self): print("C")

class D(B, C):
    pass

D().hello()        # B (theo MRO)
print(D.__mro__)   # D → B → C → A → object
```

> [!warning] Diamond problem
> Đa kế thừa có thể phức tạp. **Composition over inheritance** là pattern tốt hơn trong nhiều trường hợp.

---

## 🎨 Abstract Class

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    """Class trừu tượng — không thể instantiate."""

    @abstractmethod
    def area(self):
        pass

    @abstractmethod
    def perimeter(self):
        pass

    def describe(self):       # method bình thường vẫn được
        return f"Diện tích: {self.area()}"

class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return 3.14 * self.r ** 2

    def perimeter(self):
        return 2 * 3.14 * self.r

# Shape()    # ❌ TypeError
c = Circle(5)
c.describe()
```

---

## ✅ Composition vs Inheritance

```python
# ❌ Inheritance "is-a" — Engine không phải Car
class Car(Engine):
    pass

# ✅ Composition "has-a"
class Car:
    def __init__(self):
        self.engine = Engine()
        self.wheels = [Wheel() for _ in range(4)]

    def start(self):
        self.engine.start()
```

> [!tip] Quy tắc vàng
> **Composition** (chứa) thường linh hoạt hơn **Inheritance** (kế thừa). Chỉ dùng inheritance khi mối quan hệ thực sự là "is-a".

---

## 🛠️ Mixin Pattern

Class nhỏ chỉ cung cấp 1 chức năng cụ thể, được "trộn" vào class khác.

```python
class JSONSerializableMixin:
    def to_json(self):
        import json
        return json.dumps(self.__dict__)

class LoggingMixin:
    def log(self, msg):
        print(f"[{self.__class__.__name__}] {msg}")

class User(JSONSerializableMixin, LoggingMixin):
    def __init__(self, name):
        self.name = name

u = User("Nhân")
u.to_json()         # '{"name": "Nhân"}'
u.log("Hello")      # [User] Hello
```

---

## 🔒 Bảo vệ method không bị override

```python
from typing import final

class Base:
    @final
    def critical(self):
        return "Không được override"

class Child(Base):
    def critical(self):    # ⚠️ mypy/type-checker cảnh báo
        return "Bypassed"
```

(Chỉ cảnh báo lúc type-check, runtime vẫn cho phép.)

---

## 💪 Bài tập

1. Class `Vehicle` cha + `Car`, `Motorbike` con.
2. `Shape` abstract + `Circle`, `Rectangle`, `Triangle`.
3. Mixin `Timestampable` ghi `created_at`, `updated_at`.
4. Hệ sinh thái `Animal` → `Dog`, `Cat`, `Fish` với method `speak`, `move`.

---

## 🔗 Liên kết

- [[Class và Object]]
- [[Đa hình - Polymorphism]]
- [[Đóng gói - Encapsulation]]

#python #oop #inheritance
