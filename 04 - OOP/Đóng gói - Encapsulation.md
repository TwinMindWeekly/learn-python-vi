---
tags:
  - python
  - oop
  - encapsulation
created: 2026-05-03
---

# 🔒 Đóng gói - Encapsulation

[[MOC - Học Python|← Trang chủ]]

> [!info] Encapsulation là gì?
> Ẩn chi tiết bên trong, chỉ expose ra interface cần thiết → bảo vệ dữ liệu và giảm coupling.

---

## 🎯 Cấp độ truy cập trong Python

Python **không có** `private`/`protected` thật, dùng quy ước:

| Tiền tố | Ý nghĩa | Ví dụ |
|---|---|---|
| (không) | Public | `self.name` |
| `_x` | Protected (quy ước) | `self._id` |
| `__x` | Private (name mangling) | `self.__pin` |
| `__x__` | Magic method | `__init__` |

---

## 🧪 Ví dụ

```python
class BankAccount:
    def __init__(self, balance):
        self.owner = "User"          # public
        self._account_id = 12345     # protected
        self.__pin = "0000"          # private

    def get_pin(self):
        return self.__pin            # ✅ truy cập trong class

acc = BankAccount(1000)

acc.owner               # ✅ "User"
acc._account_id         # ⚠️ truy cập được nhưng không nên
acc.__pin               # ❌ AttributeError
acc._BankAccount__pin   # ✅ name mangling vẫn truy cập được
```

> [!tip] Name mangling
> `__attr` được Python đổi tên thành `_ClassName__attr` để tránh xung đột khi kế thừa, không phải để bảo mật.

---

## 🎁 Property — getter/setter Pythonic

Cách Pythonic để thay thế getter/setter Java-style.

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Dưới 0 tuyệt đối!")
        self._celsius = value

    @property
    def fahrenheit(self):                    # computed
        return self._celsius * 9/5 + 32

    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9   # gọi setter celsius

t = Temperature()
t.celsius = 25
print(t.fahrenheit)    # 77.0
t.fahrenheit = 100
print(t.celsius)       # 37.78
t.celsius = -300       # ❌ ValueError
```

---

## 🚫 Read-only property

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def area(self):
        return 3.14 * self._radius ** 2

c = Circle(5)
c.area            # 78.5
c.area = 100      # ❌ AttributeError (chỉ có getter)
```

---

## 🗑️ Deleter

```python
class Person:
    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name

    @name.deleter
    def name(self):
        print(f"Xóa {self._name}")
        del self._name

p = Person("Nhân")
del p.name        # Xóa Nhân
```

---

## 🪟 `__slots__` — giới hạn attribute

Mặc định Python lưu attribute trong `__dict__`. `__slots__` thay bằng tuple cố định, **tiết kiệm memory** và cấm thêm attribute mới.

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1, 2)
p.x = 10            # ✅
p.z = 5             # ❌ AttributeError
```

> [!tip] Khi nào dùng `__slots__`?
> - Tạo hàng triệu instance
> - Cần performance/memory tối ưu
> - Class đơn giản, fixed schema

---

## ✅ Best Practices

### 1. Public bằng default

Đừng "private hóa" mọi thứ. Chỉ dùng `_` khi:
- Implementation detail có thể thay đổi
- Không muốn user dựa vào

### 2. Property thay vì getter/setter

```python
# ❌ Java-style
class User:
    def get_name(self): return self._name
    def set_name(self, v): self._name = v

# ✅ Pythonic
class User:
    @property
    def name(self): return self._name

    @name.setter
    def name(self, v): self._name = v
```

### 3. Bắt đầu public, chuyển private khi cần

```python
class Config:
    def __init__(self):
        self.api_key = ""    # public ban đầu

    # Khi cần validate → chuyển thành property
    @property
    def api_key(self):
        return self._api_key

    @api_key.setter
    def api_key(self, value):
        if not value.startswith("sk-"):
            raise ValueError("Invalid key")
        self._api_key = value
```

(Vì cú pháp `obj.api_key` không đổi, không break user code.)

### 4. Tránh expose mutable internal

```python
class Cart:
    def __init__(self):
        self._items = []

    @property
    def items(self):
        return self._items.copy()       # trả về bản copy

    def add_item(self, item):
        self._items.append(item)
```

---

## 💪 Bài tập

1. Class `Person` với property `age` (validate 0-150).
2. Class `Account` private `_balance`, method `deposit`, `withdraw`.
3. Class `Rectangle` với property `area`, `perimeter` read-only.
4. Class `Settings` chỉ cho ghi 1 lần (immutable after init).

---

## 🔗 Liên kết

- [[Class và Object]]
- [[Kế thừa - Inheritance]]
- [[Magic Methods]]

#python #oop #encapsulation
