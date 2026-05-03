---
tags:
  - python
  - function
  - lambda
created: 2026-05-03
---

# λ Lambda Function

[[MOC - Học Python|← Trang chủ]]

> [!info] Lambda là gì?
> Hàm **ẩn danh** (anonymous) viết gọn 1 dòng, thường dùng cho hàm đơn giản.

---

## 🎬 Cú pháp

```python
lambda tham_so: biểu_thức

# Tương đương
def f(tham_so):
    return biểu_thức
```

### Ví dụ

```python
# Bình phương
square = lambda x: x ** 2
square(5)            # 25

# Nhiều tham số
add = lambda a, b: a + b
add(2, 3)            # 5

# Default
greet = lambda name="World": f"Hello, {name}"

# Không tham số
get_pi = lambda: 3.14159
```

---

## 🎯 Use case phổ biến

### 1. Sort với key

```python
users = [{"name": "An", "age": 30}, {"name": "Bình", "age": 25}]

users.sort(key=lambda u: u["age"])

# Sort theo nhiều trường
users.sort(key=lambda u: (u["age"], u["name"]))

# Sort giảm dần
users.sort(key=lambda u: u["age"], reverse=True)
```

### 2. Map / Filter

```python
nums = [1, 2, 3, 4, 5]

# Map
list(map(lambda x: x * 2, nums))      # [2, 4, 6, 8, 10]

# Filter
list(filter(lambda x: x > 2, nums))   # [3, 4, 5]

# Reduce (cần import)
from functools import reduce
reduce(lambda a, b: a + b, nums)      # 15
```

### 3. Callback / Event handler

```python
import tkinter as tk

button = tk.Button(text="Click", command=lambda: print("Clicked"))
```

### 4. Sort dict

```python
d = {"apple": 3, "banana": 1, "cherry": 2}

# Theo value
sorted(d.items(), key=lambda x: x[1])
# [('banana', 1), ('cherry', 2), ('apple', 3)]
```

---

## ⚖️ Lambda vs def

### ✅ Khi nào dùng lambda

- Hàm rất ngắn (1 dòng)
- Dùng 1 lần
- Truyền vào `sort`, `map`, `filter`...

```python
sorted(words, key=lambda w: len(w))
```

### ❌ Khi nào KHÔNG dùng

- Logic phức tạp
- Tái sử dụng nhiều nơi
- Cần docstring
- Có nhiều câu lệnh

```python
# ❌ Khó đọc
process = lambda x: x * 2 if x > 0 else (-x if x < -10 else 0)

# ✅ Rõ ràng hơn
def process(x):
    if x > 0:
        return x * 2
    if x < -10:
        return -x
    return 0
```

---

## 🚫 Hạn chế của lambda

- Chỉ chứa 1 **expression**, không có statement (`if`, `for`, `try`...)
- Không có docstring
- Không thể có nhiều dòng
- Hard to debug (tên là `<lambda>`)

```python
# ❌ Sai cú pháp
f = lambda x: 
    if x > 0:
        return x

# ✅ Dùng if-else expression (1 dòng)
f = lambda x: x if x > 0 else 0
```

---

## ⚠️ Bẫy late binding

```python
# ❌ Tất cả đều in 4
funcs = [lambda: i for i in range(5)]
for f in funcs:
    f()  # 4, 4, 4, 4, 4

# ✅ Bind giá trị qua default arg
funcs = [lambda i=i: i for i in range(5)]
for f in funcs:
    f()  # 0, 1, 2, 3, 4
```

---

## 💡 Pythonic alternative

Nhiều khi list comprehension/generator đẹp hơn:

```python
# Map với lambda
result = list(map(lambda x: x * 2, nums))

# List comp (Pythonic hơn)
result = [x * 2 for x in nums]

# Filter
result = list(filter(lambda x: x > 0, nums))

# List comp
result = [x for x in nums if x > 0]
```

---

## 💪 Bài tập

1. Sort list các tuple `(name, age)` theo age tăng.
2. Lọc số nguyên tố từ list dùng filter + lambda.
3. Tính tích các số trong list dùng reduce.
4. Group và sort dict theo nhiều trường.

---

## 🔗 Liên kết

- [[Hàm - Function]]
- [[Comprehension]]
- [[Decorator]]

#python #lambda
