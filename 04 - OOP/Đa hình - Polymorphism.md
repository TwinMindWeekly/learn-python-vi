---
tags:
  - python
  - oop
  - polymorphism
created: 2026-05-03
---

# 🎭 Đa hình - Polymorphism

[[MOC - Học Python|← Trang chủ]]

> [!info] Polymorphism là gì?
> "Nhiều hình dạng" — cùng một interface, nhiều cách triển khai khác nhau.

---

## 🦆 Duck Typing — đặc trưng Python

> "If it walks like a duck and quacks like a duck, it's a duck."

Python không quan tâm kiểu chính xác, chỉ quan tâm **có method/attribute cần thiết**.

```python
class Duck:
    def speak(self):
        return "Quack"

class Person:
    def speak(self):
        return "Xin chào"

def greet(thing):
    print(thing.speak())          # Không cần check type!

greet(Duck())     # Quack
greet(Person())   # Xin chào
```

---

## 🎨 Method Override

```python
class Animal:
    def sound(self):
        return "Generic sound"

class Dog(Animal):
    def sound(self):
        return "Woof"

class Cat(Animal):
    def sound(self):
        return "Meow"

# Cùng interface, hành vi khác nhau
animals = [Dog(), Cat(), Animal()]
for a in animals:
    print(a.sound())  # Woof, Meow, Generic sound
```

---

## 🔧 Operator Overloading

Cùng toán tử `+`, `*`... có thể có nghĩa khác nhau cho từng class.

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(1, 2)
v2 = Vector(3, 4)
v1 + v2     # Vector(4, 6)
v1 * 3      # Vector(3, 6)
```

→ Chi tiết: [[Magic Methods]]

---

## 🎯 Polymorphism với Abstract Base

```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):
    @abstractmethod
    def pay(self, amount):
        pass

class CreditCardPayment(PaymentProcessor):
    def pay(self, amount):
        return f"Thanh toán {amount} qua CC"

class PayPalPayment(PaymentProcessor):
    def pay(self, amount):
        return f"Thanh toán {amount} qua PayPal"

class MoMoPayment(PaymentProcessor):
    def pay(self, amount):
        return f"Thanh toán {amount} qua MoMo"

# Code chính chỉ phụ thuộc abstract
def checkout(processor: PaymentProcessor, amount: int):
    return processor.pay(amount)

checkout(CreditCardPayment(), 100)
checkout(MoMoPayment(), 50)
```

---

## 🤝 Protocol (PEP 544) — Duck typing kiểu chặt

Python 3.8+ cho phép định nghĩa "interface" dùng `Protocol`.

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> None: ...

class Circle:
    def draw(self):
        print("○")

class Square:
    def draw(self):
        print("□")

def render(shape: Drawable):
    shape.draw()

render(Circle())   # ✅ Circle có method draw
render(Square())   # ✅
render("hello")    # ⚠️ mypy báo lỗi
```

> [!tip] Protocol vs ABC
> - **ABC**: phải kế thừa rõ ràng
> - **Protocol**: structural — chỉ cần có method phù hợp

---

## 🔄 Cùng tên function khác kiểu

Python không hỗ trợ method overloading như Java/C++. Dùng cách khác:

### Default args

```python
class Greeter:
    def greet(self, name=None):
        if name:
            return f"Hello, {name}"
        return "Hello"
```

### `@functools.singledispatch`

Dispatch theo kiểu của tham số đầu.

```python
from functools import singledispatch

@singledispatch
def process(arg):
    raise NotImplementedError

@process.register(int)
def _(arg):
    return f"int: {arg * 2}"

@process.register(str)
def _(arg):
    return f"str: {arg.upper()}"

@process.register(list)
def _(arg):
    return f"list len: {len(arg)}"

process(5)         # int: 10
process("hi")      # str: HI
process([1, 2])    # list len: 2
```

---

## 💪 Bài tập

1. Class `Shape` + nhiều subclass, gọi chung `area()`.
2. Hệ thống animal `Dog`, `Cat`, `Bird` → `feed(animal)`.
3. Vector toán học với `+`, `-`, `*` (scalar và dot).
4. Logger với nhiều backend: console, file, database (cùng `log()`).

---

## 🔗 Liên kết

- [[Class và Object]]
- [[Kế thừa - Inheritance]]
- [[Magic Methods]]
- [[Type Hints]]

#python #oop #polymorphism
