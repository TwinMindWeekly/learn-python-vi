---
tags:
  - python
  - cơ-bản
  - loop
created: 2026-05-03
---

# 🔁 Vòng lặp

[[MOC - Học Python|← Trang chủ]]

---

## 🔄 for loop

Python `for` lặp qua **iterable** (list, str, dict, range...).

```python
# Lặp qua list
for ten in ["An", "Bình", "Châu"]:
    print(ten)

# Lặp qua chuỗi
for ky_tu in "Python":
    print(ky_tu)

# Lặp qua dict
nguoi = {"name": "Nhân", "age": 25}
for key, value in nguoi.items():
    print(f"{key}: {value}")
```

---

## 🔢 range()

```python
range(5)         # 0, 1, 2, 3, 4
range(2, 6)      # 2, 3, 4, 5
range(0, 10, 2)  # 0, 2, 4, 6, 8
range(10, 0, -1) # 10, 9, 8, ..., 1

for i in range(5):
    print(i)
```

---

## ⏳ while loop

Lặp khi điều kiện còn `True`.

```python
dem = 0
while dem < 5:
    print(dem)
    dem += 1

# Vòng lặp vô hạn (cần break để thoát)
while True:
    cmd = input("Nhập lệnh (q để thoát): ")
    if cmd == "q":
        break
```

---

## 🛑 break, continue, else

### break — thoát khỏi vòng lặp

```python
for i in range(10):
    if i == 5:
        break
    print(i)
# In: 0 1 2 3 4
```

### continue — bỏ qua lần lặp hiện tại

```python
for i in range(5):
    if i % 2 == 0:
        continue
    print(i)
# In: 1 3
```

### else trên vòng lặp (Pythonic)

`else` chạy khi vòng lặp **kết thúc bình thường** (không qua `break`).

```python
for x in [1, 2, 3]:
    if x == 5:
        print("Tìm thấy")
        break
else:
    print("Không tìm thấy")  # Chạy
```

---

## 🌟 enumerate() — lấy index + value

```python
fruits = ["apple", "banana", "cherry"]

# ❌ Cách C-style
for i in range(len(fruits)):
    print(i, fruits[i])

# ✅ Pythonic
for i, fruit in enumerate(fruits):
    print(i, fruit)

# Bắt đầu từ 1
for i, fruit in enumerate(fruits, start=1):
    print(i, fruit)
```

---

## 🤝 zip() — lặp song song

```python
ten = ["An", "Bình", "Châu"]
tuoi = [25, 30, 22]

for n, t in zip(ten, tuoi):
    print(f"{n}: {t} tuổi")
```

---

## 🔄 reversed() — đảo ngược

```python
for x in reversed([1, 2, 3]):
    print(x)
# 3 2 1
```

---

## 🧪 Lồng vòng lặp

```python
# In bảng cửu chương
for i in range(2, 10):
    for j in range(1, 11):
        print(f"{i} x {j} = {i*j}")
    print()
```

> [!warning] Hiệu năng
> Vòng lặp lồng nhau có độ phức tạp `O(n*m)`. Khi xử lý lượng lớn dữ liệu, cân nhắc dùng `set`, `dict`, hoặc thuật toán khác.

---

## ⚡ Pythonic tips

```python
# Đếm số lần xuất hiện
from collections import Counter
counts = Counter("abracadabra")

# Tổng / max / min
total = sum(range(100))
biggest = max([3, 1, 4, 1, 5, 9])
smallest = min([3, 1, 4, 1, 5, 9])

# Kiểm tra all/any
all([True, True, False])  # False
any([False, False, True]) # True
```

---

## 💪 Bài tập

1. In bảng cửu chương từ 2 đến 9.
2. Đếm số nguyên tố nhỏ hơn 100.
3. Tính tổng các chữ số của một số.
4. Đảo ngược chuỗi không dùng slice.

---

## 🔗 Liên kết

- [[Câu lệnh điều kiện]]
- [[List - Danh sách]]
- [[Comprehension]]
- [[Generator]]

#python #cơ-bản
