---
tags:
  - python
  - data-structure
  - set
created: 2026-05-03
---

# 🎯 Set - Tập hợp

[[MOC - Học Python|← Trang chủ]]

> [!info] Set là gì?
> Tập hợp **không có thứ tự**, **không trùng lặp**, **mutable**. Phần tử phải **hashable**.

---

## 🎬 Khai báo

```python
empty = set()              # ⚠️ Không phải {}, đó là dict!
s = {1, 2, 3}
s = {1, 2, 2, 3, 3}        # → {1, 2, 3} (tự loại trùng)
s = set([1, 2, 3])
s = set("hello")           # {'h', 'e', 'l', 'o'}
```

---

## ✏️ Thêm/xóa

```python
s = {1, 2, 3}

s.add(4)                  # {1, 2, 3, 4}
s.update([5, 6, 7])       # {1, 2, 3, 4, 5, 6, 7}

s.remove(7)               # raise nếu không có
s.discard(99)             # không raise nếu không có
popped = s.pop()          # xóa & trả về phần tử ngẫu nhiên
s.clear()                 # rỗng
```

---

## 🔬 Phép toán tập hợp

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

# Hợp (union)
a | b                # {1, 2, 3, 4, 5, 6}
a.union(b)

# Giao (intersection)
a & b                # {3, 4}
a.intersection(b)

# Hiệu (difference)
a - b                # {1, 2}
a.difference(b)

# Hiệu đối xứng (symmetric difference)
a ^ b                # {1, 2, 5, 6}
a.symmetric_difference(b)
```

### Phiên bản in-place

```python
a |= b   # a.update(b)
a &= b   # a.intersection_update(b)
a -= b   # a.difference_update(b)
a ^= b   # a.symmetric_difference_update(b)
```

---

## 🔍 Kiểm tra quan hệ

```python
a = {1, 2, 3}
b = {1, 2}

b.issubset(a)         # True (b ⊆ a)
b <= a                # True
a.issuperset(b)       # True (a ⊇ b)
a >= b                # True
a.isdisjoint({4, 5})  # True (không có phần tử chung)

3 in a                # True
3 not in b            # True
```

---

## 🧊 Frozenset

Set bất biến, có thể làm key của dict / phần tử của set.

```python
fs = frozenset([1, 2, 3])
fs.add(4)  # ❌ AttributeError

# Dùng làm key
d = {frozenset([1, 2]): "a", frozenset([3, 4]): "b"}
```

---

## ⚡ Use case phổ biến

### 1. Loại bỏ trùng lặp

```python
ds = [1, 2, 2, 3, 3, 3, 4]
unique = list(set(ds))    # [1, 2, 3, 4] — mất thứ tự

# Giữ thứ tự
unique = list(dict.fromkeys(ds))  # [1, 2, 3, 4]
```

### 2. Kiểm tra membership nhanh

```python
# ❌ Chậm với list lớn
allowed = ["admin", "user", "guest"]
if role in allowed:    # O(n)
    ...

# ✅ Nhanh với set
allowed = {"admin", "user", "guest"}
if role in allowed:    # O(1)
    ...
```

### 3. Tìm phần tử khác/chung

```python
ban_be_ve_phim = {"An", "Bình", "Châu"}
ban_be_ve_sach = {"Bình", "Dũng", "An"}

# Cả hai
ca_hai = ban_be_ve_phim & ban_be_ve_sach  # {'An', 'Bình'}

# Chỉ phim
chi_phim = ban_be_ve_phim - ban_be_ve_sach  # {'Châu'}
```

### 4. Đếm phần tử duy nhất

```python
text = "abracadabra"
unique_chars = len(set(text))  # 5
```

---

## 📊 Hiệu năng

| Thao tác | Set | List |
|---|---|---|
| `add` | O(1) | O(1) append |
| `in` | O(1) | O(n) |
| `remove` | O(1) | O(n) |
| Sort | ❌ (không có thứ tự) | O(n log n) |

---

## ⚠️ Bẫy

```python
# Set rỗng
s = {}    # ❌ Đây là dict
s = set() # ✅

# Phần tử phải hashable
s = {[1, 2]}    # ❌ TypeError (list không hashable)
s = {(1, 2)}    # ✅ tuple OK
s = {frozenset([1, 2])}  # ✅
```

---

## 💪 Bài tập

1. Tìm phần tử chung của 3 list.
2. Kiểm tra 2 chuỗi là anagram (đảo chữ).
3. Đếm số ký tự duy nhất trong câu.
4. Tìm phần tử xuất hiện đúng 1 lần.

---

## 🔗 Liên kết

- [[List - Danh sách]]
- [[Dictionary - Từ điển]]
- [[Comprehension]]

#python #set
