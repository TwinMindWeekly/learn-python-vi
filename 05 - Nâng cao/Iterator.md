---
tags:
  - python
  - advanced
  - iterator
created: 2026-05-03
---

# 🔄 Iterator

[[MOC - Học Python|← Trang chủ]]

> [!info] Iterator là gì?
> Object có thể **lặp** qua được. Tuân thủ giao thức **iter / next**.

---

## 🔍 Iterable vs Iterator

- **Iterable**: object có thể lặp (list, str, dict, set, file...). Có `__iter__()`.
- **Iterator**: object thực thi việc lặp. Có cả `__iter__()` và `__next__()`.

```python
ds = [1, 2, 3]              # iterable
it = iter(ds)               # iterator

next(it)    # 1
next(it)    # 2
next(it)    # 3
next(it)    # ❌ StopIteration
```

---

## 🔧 for ... in ... thực sự làm gì?

```python
# Đây
for x in [1, 2, 3]:
    print(x)

# Tương đương
it = iter([1, 2, 3])
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

---

## 🎨 Tạo Iterator tùy chỉnh

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        n = self.current
        self.current -= 1
        return n

for x in Countdown(3):
    print(x)   # 3, 2, 1
```

> [!tip] Iterator vs Generator
> Generator function (với `yield`) là cách **đơn giản hơn** để tạo iterator. Hầu như luôn dùng generator thay vì class.

```python
def countdown(start):
    while start > 0:
        yield start
        start -= 1
```

---

## 🪞 `__iter__` trên container

Class container nên có `__iter__` riêng tách biệt khỏi `__next__`.

```python
class Bookshelf:
    def __init__(self):
        self.books = []

    def add(self, book):
        self.books.append(book)

    def __iter__(self):
        return iter(self.books)    # ủy quyền cho list

shelf = Bookshelf()
shelf.add("Python")
shelf.add("Go")

for b in shelf:
    print(b)
```

Có thể lặp **nhiều lần** vì mỗi lần `iter()` trả iterator mới.

---

## 🧰 Hàm built-in iterator

```python
# enumerate
for i, val in enumerate(["a", "b", "c"]):
    print(i, val)

# zip
for a, b in zip([1, 2, 3], ["a", "b", "c"]):
    print(a, b)

# zip_longest (cho list khác độ dài)
from itertools import zip_longest
list(zip_longest([1, 2, 3], ["a", "b"], fillvalue="?"))

# reversed
list(reversed([1, 2, 3]))   # [3, 2, 1]

# sorted
list(sorted([3, 1, 2]))     # [1, 2, 3]

# map / filter
list(map(str, [1, 2, 3]))                # ['1','2','3']
list(filter(lambda x: x > 0, [-1, 0, 1])) # [1]

# any / all
all([True, True, False])    # False
any([False, False, True])   # True
```

---

## 🎯 Lazy với map/filter

`map`, `filter`, `zip`, `enumerate`, `reversed` đều trả về **iterator lazy**.

```python
m = map(lambda x: x*2, [1, 2, 3])
print(m)        # <map object>
list(m)         # [2, 4, 6]
list(m)         # [] — đã cạn!
```

---

## ⚠️ Bẫy

```python
# ❌ Iterator cạn rồi không xài lại được
nums = iter([1, 2, 3])
sum(nums)   # 6
sum(nums)   # 0

# ✅ Iterable thì lặp lại được
nums = [1, 2, 3]
sum(nums)   # 6
sum(nums)   # 6
```

---

## 🌀 itertools nâng cao

```python
from itertools import (
    chain, compress, dropwhile, takewhile,
    islice, tee, starmap, pairwise
)

# chain - nối nhiều iterable
list(chain([1, 2], [3], [4, 5]))   # [1,2,3,4,5]

# islice - cắt
list(islice(range(20), 2, 10, 2))   # [2, 4, 6, 8]

# tee - nhân bản iterator
a, b = tee([1, 2, 3])
list(a)   # [1, 2, 3]
list(b)   # [1, 2, 3]

# starmap
list(starmap(pow, [(2, 3), (3, 2)]))  # [8, 9]

# pairwise (3.10+)
list(pairwise([1, 2, 3, 4]))   # [(1,2), (2,3), (3,4)]
```

---

## 💪 Bài tập

1. Iterator class `RangeStep(start, stop, step)`.
2. Iterator class lặp qua các dòng của file.
3. Iterator vô hạn cycle qua list.
4. Cài `windowed(iter, n)` — sliding window.

---

## 🔗 Liên kết

- [[Generator]]
- [[Vòng lặp]]
- [[Magic Methods]]

#python #iterator
