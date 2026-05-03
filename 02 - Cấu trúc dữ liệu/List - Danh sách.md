---
tags:
  - python
  - data-structure
  - list
created: 2026-05-03
---

# 📋 List - Danh sách

[[MOC - Học Python|← Trang chủ]]

> [!info] List là gì?
> List là **mảng động**, **có thứ tự**, **mutable**, có thể chứa nhiều kiểu khác nhau.

---

## 🎬 Khai báo

```python
empty = []
numbers = [1, 2, 3, 4, 5]
mixed = [1, "two", 3.0, True, None]
nested = [[1, 2], [3, 4], [5, 6]]

# Từ iterable
list("abc")           # ['a', 'b', 'c']
list(range(5))        # [0, 1, 2, 3, 4]

# List với giá trị lặp
zeros = [0] * 5       # [0, 0, 0, 0, 0]
```

---

## 🎯 Truy cập & Slicing

```python
ds = [10, 20, 30, 40, 50]

ds[0]          # 10
ds[-1]         # 50 (cuối)
ds[1:4]        # [20, 30, 40]
ds[:3]         # [10, 20, 30]
ds[::2]        # [10, 30, 50] (bước 2)
ds[::-1]       # [50, 40, 30, 20, 10] (đảo)

len(ds)        # 5
```

---

## ✏️ Thêm/sửa/xóa

```python
ds = [1, 2, 3]

# Thêm
ds.append(4)            # [1, 2, 3, 4]
ds.insert(0, 0)         # [0, 1, 2, 3, 4]
ds.extend([5, 6])       # [0, 1, 2, 3, 4, 5, 6]
ds += [7]               # [0, 1, 2, 3, 4, 5, 6, 7]

# Sửa
ds[0] = 100             # [100, 1, 2, ...]
ds[1:3] = [10, 20, 30]  # thay slice (có thể đổi độ dài)

# Xóa
ds.remove(2)            # xóa giá trị 2 đầu tiên
ds.pop()                # xóa & trả về phần tử cuối
ds.pop(0)               # xóa & trả về phần tử đầu
del ds[0]               # xóa theo index
del ds[1:3]             # xóa slice
ds.clear()              # xóa hết
```

---

## 🔍 Tìm kiếm & Đếm

```python
ds = [1, 2, 3, 2, 1]

ds.index(2)       # 1 (vị trí đầu tiên)
ds.count(2)       # 2 (số lần xuất hiện)
2 in ds           # True
2 not in ds       # False
```

---

## 🔃 Sắp xếp

```python
ds = [3, 1, 4, 1, 5, 9, 2, 6]

# In-place
ds.sort()                  # [1, 1, 2, 3, 4, 5, 6, 9]
ds.sort(reverse=True)      # [9, 6, 5, 4, 3, 2, 1, 1]

# Tạo bản mới
sorted_ds = sorted(ds)
sorted_ds = sorted(ds, reverse=True)

# Sort theo key
words = ["banana", "apple", "cherry"]
words.sort(key=len)        # ['apple', 'banana', 'cherry']

# Sort dict theo field
users = [{"name": "An", "age": 30}, {"name": "Bình", "age": 25}]
users.sort(key=lambda u: u["age"])
```

### Đảo ngược

```python
ds.reverse()        # in-place
list(reversed(ds))  # tạo bản mới
ds[::-1]            # slice
```

---

## ✨ List Comprehension

Cách Pythonic để tạo list mới từ iterable.

```python
# Cú pháp: [biểu_thức for biến in iterable if điều_kiện]

# Bình phương
[x**2 for x in range(5)]            # [0, 1, 4, 9, 16]

# Với điều kiện
[x for x in range(20) if x % 2 == 0] # [0, 2, 4, ..., 18]

# Lồng nhau
matrix = [[1,2,3], [4,5,6], [7,8,9]]
flat = [x for row in matrix for x in row]  # [1,2,...,9]

# If-else trong expression
["chẵn" if x % 2 == 0 else "lẻ" for x in range(5)]
```

→ Chi tiết: [[Comprehension]]

---

## 🧪 Hàm built-in hữu ích

```python
ds = [3, 1, 4, 1, 5]

sum(ds)            # 14
max(ds)            # 5
min(ds)            # 1
len(ds)            # 5
sum(ds) / len(ds)  # 2.8 (trung bình)

all([True, True, True])    # True
any([False, False, True])  # True

# Enumerate
for i, val in enumerate(ds, start=1):
    print(i, val)

# Zip
a = [1, 2, 3]
b = ["a", "b", "c"]
list(zip(a, b))    # [(1,'a'), (2,'b'), (3,'c')]
```

---

## ⚠️ Bẫy thường gặp

### Copy nông vs sâu

```python
# Reference (nguy hiểm)
a = [1, 2, 3]
b = a
b.append(4)
print(a)  # [1, 2, 3, 4] ❌

# Copy nông
b = a.copy()
b = a[:]
b = list(a)

# Copy sâu (cho list lồng)
import copy
b = copy.deepcopy(a)
```

### Default argument

```python
# ❌ NGUY HIỂM
def add(x, ds=[]):  # ds chia sẻ giữa các lần gọi
    ds.append(x)
    return ds

# ✅ ĐÚNG
def add(x, ds=None):
    if ds is None:
        ds = []
    ds.append(x)
    return ds
```

### Nhân list lồng

```python
# ❌ Sai — tất cả các hàng cùng reference
matrix = [[0] * 3] * 3
matrix[0][0] = 1
print(matrix)  # [[1,0,0], [1,0,0], [1,0,0]]

# ✅ Đúng
matrix = [[0] * 3 for _ in range(3)]
```

---

## 📊 Hiệu năng

| Thao tác | Độ phức tạp |
|---|---|
| Index `ds[i]` | O(1) |
| `append`, `pop` cuối | O(1) |
| `insert(0)`, `pop(0)` | O(n) |
| `in`, `index` | O(n) |
| `sort` | O(n log n) |

> [!tip] Cần queue?
> Thay vì `pop(0)`, dùng `collections.deque`:
> ```python
> from collections import deque
> q = deque([1, 2, 3])
> q.popleft()  # O(1)
> ```

---

## 💪 Bài tập

1. Tìm phần tử lớn thứ 2 trong list.
2. Loại bỏ trùng lặp giữ thứ tự.
3. Gộp 2 list đã sort thành 1 list sort.
4. Xoay list trái N bước.

---

## 🔗 Liên kết

- [[Tuple - Bộ]]
- [[Comprehension]]
- [[Vòng lặp]]

#python #list
