---
tags:
  - python
  - data-structure
  - tuple
created: 2026-05-03
---

# 🔒 Tuple - Bộ

[[MOC - Học Python|← Trang chủ]]

> [!info] Tuple = List bất biến
> Tuple giống list nhưng **không thể sửa đổi**, có hash → dùng được làm key của dict.

---

## 🎬 Khai báo

```python
empty = ()
single = (1,)              # ⚠️ Phải có dấu phẩy!
single_wrong = (1)         # ❌ Đây là số 1, không phải tuple

t = (1, 2, 3)
t = 1, 2, 3                # Không cần ngoặc cũng được
t = tuple([1, 2, 3])       # Từ list

mixed = (1, "two", 3.0)
nested = ((1, 2), (3, 4))
```

---

## 🎯 Truy cập (giống list)

```python
t = (10, 20, 30, 40)

t[0]        # 10
t[-1]       # 40
t[1:3]      # (20, 30)
len(t)      # 4

20 in t     # True
t.count(20) # 1
t.index(30) # 2
```

> [!warning] Tuple **immutable**
> ```python
> t[0] = 100  # ❌ TypeError
> t.append(5) # ❌ AttributeError
> ```

---

## 🎁 Unpacking — siêu mạnh

```python
# Cơ bản
a, b, c = (1, 2, 3)

# Hoán đổi không cần biến tạm
a, b = b, a

# Với *
first, *middle, last = (1, 2, 3, 4, 5)
# first=1, middle=[2,3,4], last=5

a, *rest = [1, 2, 3, 4]
# a=1, rest=[2,3,4]

# Bỏ qua phần tử
_, x, _ = (1, 2, 3)

# Trong vòng lặp
points = [(1, 2), (3, 4), (5, 6)]
for x, y in points:
    print(x, y)
```

---

## 🎯 Khi nào dùng tuple thay list?

| Tình huống | Dùng |
|---|---|
| Cần immutable | tuple |
| Cần làm key dict / phần tử của set | tuple |
| Trả về nhiều giá trị từ hàm | tuple |
| Dữ liệu cố định, có ý nghĩa cấu trúc | tuple |
| Sửa đổi thường xuyên | list |

```python
# Trả về nhiều giá trị
def chia_lay_du(a, b):
    return a // b, a % b   # tuple

q, r = chia_lay_du(10, 3)
```

---

## 🏷️ Named Tuple

Tuple có tên field — code dễ đọc hơn.

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)

p.x          # 3
p.y          # 4
p[0]         # 3 (vẫn truy cập như tuple)

# Bất biến
p.x = 10     # ❌ AttributeError

# Methods
p._asdict()           # {'x': 3, 'y': 4}
p._replace(x=10)      # Point(x=10, y=4)
```

### Hiện đại hơn: `typing.NamedTuple`

```python
from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float

    def distance(self, other: "Point") -> float:
        return ((self.x - other.x)**2 + (self.y - other.y)**2)**0.5

p = Point(3, 4)
p.distance(Point(0, 0))  # 5.0
```

---

## 📊 So sánh

| | List | Tuple |
|---|---|---|
| Cú pháp | `[1,2,3]` | `(1,2,3)` |
| Mutable | ✅ | ❌ |
| Hashable | ❌ | ✅ |
| Hiệu năng | Chậm hơn | Nhanh hơn |
| Memory | Nhiều hơn | Ít hơn |
| Dùng làm dict key | ❌ | ✅ |

---

## 💪 Bài tập

1. Hàm trả về (min, max, avg) của list.
2. Đếm số lần xuất hiện mỗi điểm trong list tuple.
3. Tạo named tuple `Student` và sort theo điểm.

---

## 🔗 Liên kết

- [[List - Danh sách]]
- [[Dictionary - Từ điển]]
- [[Hàm - Function]]

#python #tuple
