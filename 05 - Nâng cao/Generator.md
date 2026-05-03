---
tags:
  - python
  - advanced
  - generator
created: 2026-05-03
---

# 🌊 Generator

[[MOC - Học Python|← Trang chủ]]

> [!info] Generator là gì?
> Hàm sản xuất giá trị **lười (lazy)** — chỉ tạo khi cần. Tiết kiệm RAM, hỗ trợ stream dữ liệu vô hạn.

---

## 🎬 Generator function

Dùng `yield` thay vì `return`.

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1

for x in count_up_to(5):
    print(x)   # 1, 2, 3, 4, 5
```

### `yield` vs `return`

- `return`: thoát hàm, trả 1 giá trị.
- `yield`: **tạm dừng** hàm, trả giá trị, **giữ trạng thái**.

```python
gen = count_up_to(3)
next(gen)   # 1
next(gen)   # 2
next(gen)   # 3
next(gen)   # ❌ StopIteration
```

---

## 🎁 Generator expression

Cú pháp gọn như list comp nhưng lười.

```python
# List (eager — load hết RAM)
squares = [x**2 for x in range(1_000_000)]

# Generator (lazy)
squares_gen = (x**2 for x in range(1_000_000))

# Truyền vào aggregation
total = sum(x**2 for x in range(1_000_000))   # không cần ngoặc khi là arg duy nhất
```

---

## 🌟 Use case

### 1. Đọc file lớn

```python
def read_large_file(path):
    with open(path, "r", encoding="utf-8") as f:
        for line in f:
            yield line.strip()

for line in read_large_file("huge.log"):
    if "ERROR" in line:
        print(line)
```

### 2. Pipeline xử lý dữ liệu

```python
def numbers():
    for i in range(100):
        yield i

def squared(nums):
    for n in nums:
        yield n ** 2

def evens(nums):
    for n in nums:
        if n % 2 == 0:
            yield n

# Pipeline lazy
result = sum(evens(squared(numbers())))
```

### 3. Vô hạn

```python
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

from itertools import islice
list(islice(fibonacci(), 10))
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

---

## 🔄 yield from

Ủy quyền cho generator khác.

```python
def gen1():
    yield 1
    yield 2

def gen2():
    yield 0
    yield from gen1()       # tương đương "for x in gen1(): yield x"
    yield 3

list(gen2())   # [0, 1, 2, 3]
```

---

## 📨 send() — gửi dữ liệu vào generator

```python
def echo():
    while True:
        received = yield
        print(f"Nhận: {received}")

gen = echo()
next(gen)         # khởi động
gen.send("hello") # Nhận: hello
gen.send("world") # Nhận: world
```

---

## 🌀 itertools — vũ khí mạnh

```python
from itertools import (
    count, cycle, repeat,
    chain, islice,
    combinations, permutations, product,
    groupby, accumulate, takewhile, dropwhile
)

# Đếm vô hạn
list(islice(count(10, 2), 5))    # [10, 12, 14, 16, 18]

# Cycle
gen = cycle("ABC")
[next(gen) for _ in range(7)]    # ['A','B','C','A','B','C','A']

# Chain
list(chain([1, 2], [3, 4]))      # [1, 2, 3, 4]

# Combinations
list(combinations([1, 2, 3], 2)) # [(1,2), (1,3), (2,3)]

# Tích đề các
list(product([1, 2], ["a", "b"]))
# [(1,'a'), (1,'b'), (2,'a'), (2,'b')]

# Group
from operator import itemgetter
data = [("a", 1), ("a", 2), ("b", 3)]
for key, group in groupby(data, key=itemgetter(0)):
    print(key, list(group))

# Cộng dồn
list(accumulate([1, 2, 3, 4]))   # [1, 3, 6, 10]
```

---

## 📊 Generator vs List

| | List | Generator |
|---|---|---|
| Memory | Load hết | Lazy, từng phần tử |
| Reuse | Có thể lặp nhiều lần | Chỉ 1 lần! |
| Random access | `ds[i]` | ❌ phải `next` tuần tự |
| Tốc độ | Tạo chậm, truy cập nhanh | Tạo nhanh, truy cập tuần tự |

```python
gen = (x**2 for x in range(5))
list(gen)      # [0, 1, 4, 9, 16]
list(gen)      # [] — đã cạn
```

---

## ⚠️ Bẫy

### Generator chỉ chạy 1 lần

```python
gen = (x for x in range(3))
print(sum(gen))    # 3
print(sum(gen))    # 0 — đã cạn!
```

### Khó debug

Generator giữ trạng thái, in giữa chừng có thể khó hiểu.

---

## 💪 Bài tập

1. Generator sinh số nguyên tố vô hạn.
2. Generator đọc CSV theo từng row.
3. Generator pipeline: đọc log → lọc ERROR → đếm.
4. Cài đặt `range_step` (giống `range`) bằng generator.

---

## 🔗 Liên kết

- [[Iterator]]
- [[Comprehension]]
- [[Async và Await]]

#python #generator
