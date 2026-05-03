---
tags:
  - python
  - data-structure
  - comprehension
  - pythonic
created: 2026-05-03
---

# 🎁 Comprehension - Cú pháp gọn

[[MOC - Học Python|← Trang chủ]]

> [!info] Comprehension là gì?
> Cú pháp Pythonic để tạo list/dict/set/generator chỉ trong **một dòng**.

---

## 📋 List Comprehension

### Cú pháp

```python
[expression for item in iterable if condition]
```

### Ví dụ cơ bản

```python
# Bình phương 0..9
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Lọc chẵn
evens = [x for x in range(20) if x % 2 == 0]

# Biến đổi chuỗi
words = ["hello", "world"]
upper = [w.upper() for w in words]

# If-else trong expression
labels = ["chẵn" if x % 2 == 0 else "lẻ" for x in range(5)]
```

### Lồng nhau

```python
# Flatten matrix
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [x for row in matrix for x in row]
# [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Tạo matrix
matrix = [[i*j for j in range(3)] for i in range(3)]

# Cặp (i, j) thỏa điều kiện
pairs = [(i, j) for i in range(3) for j in range(3) if i != j]
```

---

## 📔 Dict Comprehension

```python
# Cú pháp
{key_expr: val_expr for item in iterable if condition}

# Bình phương
{x: x**2 for x in range(5)}

# Từ 2 list
keys = ["a", "b", "c"]
vals = [1, 2, 3]
d = {k: v for k, v in zip(keys, vals)}

# Đảo
{v: k for k, v in d.items()}

# Lọc
{k: v for k, v in d.items() if v > 1}
```

---

## 🎯 Set Comprehension

```python
# Cú pháp giống list nhưng dùng {}
{x**2 for x in range(10)}

# Loại trùng + biến đổi
{w.lower() for w in ["Hello", "HELLO", "hello"]}
# {'hello'}
```

---

## 🌊 Generator Expression

Giống list comp nhưng dùng `()` — **lười**, không tạo list trong RAM.

```python
# Eager (list)
sum([x**2 for x in range(1_000_000)])

# Lazy (generator) — tiết kiệm RAM
sum(x**2 for x in range(1_000_000))

# Sử dụng
gen = (x**2 for x in range(5))
next(gen)  # 0
next(gen)  # 1
```

> [!tip] Khi nào dùng generator?
> - Dữ liệu rất lớn không cần load hết vào RAM
> - Chỉ cần lặp qua 1 lần
> - Truyền vào hàm aggregation (`sum`, `max`, `any`...)

---

## 🎨 So sánh các kiểu

```python
data = [1, 2, 3, 4, 5]

list_c  = [x*2 for x in data]    # [2, 4, 6, 8, 10]
set_c   = {x*2 for x in data}    # {2, 4, 6, 8, 10}
dict_c  = {x: x*2 for x in data} # {1:2, 2:4, ...}
gen_c   = (x*2 for x in data)    # <generator>
```

---

## ⚖️ Comprehension vs vòng lặp

```python
# Vòng lặp truyền thống
result = []
for x in range(10):
    if x % 2 == 0:
        result.append(x**2)

# Comprehension (Pythonic)
result = [x**2 for x in range(10) if x % 2 == 0]
```

> [!warning] Khi nào KHÔNG dùng comprehension?
> - Logic phức tạp (>2 if/else lồng)
> - Có side effect (`print`, `append` vào list khác)
> - Khó đọc — readability quan trọng hơn ngắn gọn

```python
# ❌ Khó đọc
result = [x if x > 0 else -x if x < -10 else 0 for x in data]

# ✅ Rõ ràng hơn
result = []
for x in data:
    if x > 0:
        result.append(x)
    elif x < -10:
        result.append(-x)
    else:
        result.append(0)
```

---

## 🔬 Các pattern thường gặp

### Lọc & Map

```python
nums = [1, -2, 3, -4, 5]

# Lấy giá trị tuyệt đối số dương
[abs(x) for x in nums if x > 0]   # [1, 3, 5]

# Map: chuyển đơn vị
celsius = [0, 10, 20, 30]
fahrenheit = [c * 9/5 + 32 for c in celsius]
```

### Đếm & Group

```python
words = ["apple", "banana", "cherry", "avocado"]

# Đếm bắt đầu bằng 'a'
sum(1 for w in words if w.startswith("a"))   # 2

# Group by chữ cái đầu
from collections import defaultdict
groups = defaultdict(list)
for w in words:
    groups[w[0]].append(w)
```

### Transpose matrix

```python
matrix = [[1, 2, 3], [4, 5, 6]]

# Cách Pythonic
transposed = [list(row) for row in zip(*matrix)]
# [[1, 4], [2, 5], [3, 6]]
```

### Khử trùng giữ thứ tự

```python
seen = set()
unique = [x for x in data if not (x in seen or seen.add(x))]
```

---

## 💪 Bài tập

1. Tạo list các số chia hết cho 3 và 5 từ 1-100.
2. Đảo key-value của dict (chỉ lấy value duy nhất).
3. Đếm độ dài từ trong câu, trả về dict.
4. Tạo bảng cửu chương 9x9 dạng nested list.
5. Flatten nested list sâu 2 cấp.

---

## 🔗 Liên kết

- [[List - Danh sách]]
- [[Dictionary - Từ điển]]
- [[Generator]]
- [[Iterator]]

#python #pythonic
