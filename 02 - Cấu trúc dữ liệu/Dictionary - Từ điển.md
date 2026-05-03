---
tags:
  - python
  - data-structure
  - dict
created: 2026-05-03
---

# 📔 Dictionary - Từ điển

[[MOC - Học Python|← Trang chủ]]

> [!info] Dict là gì?
> Cấu trúc **key → value**, mutable, **giữ thứ tự chèn** (Python 3.7+). Tra cứu O(1).

---

## 🎬 Khai báo

```python
empty = {}
d = {"name": "Nhân", "age": 25}
d = dict(name="Nhân", age=25)
d = dict([("a", 1), ("b", 2)])

# Từ 2 list
keys = ["a", "b", "c"]
vals = [1, 2, 3]
d = dict(zip(keys, vals))

# Tất cả key cùng value
d = dict.fromkeys(["a", "b", "c"], 0)  # {'a':0, 'b':0, 'c':0}
```

---

## 🎯 Truy cập

```python
d = {"name": "Nhân", "age": 25}

d["name"]              # 'Nhân'
d["unknown"]           # ❌ KeyError

# An toàn: get()
d.get("name")          # 'Nhân'
d.get("unknown")       # None
d.get("unknown", "N/A") # 'N/A' (default)

# Kiểm tra
"name" in d            # True
"name" not in d        # False
```

---

## ✏️ Thêm/sửa/xóa

```python
d = {"a": 1, "b": 2}

# Thêm/sửa
d["c"] = 3                       # {'a':1, 'b':2, 'c':3}
d["a"] = 100                     # update
d.update({"d": 4, "e": 5})       # gộp dict
d.update(f=6)                    # kwargs

# Xóa
del d["a"]
val = d.pop("b")                 # xóa & trả về
val = d.pop("z", None)           # default nếu không có
key, val = d.popitem()           # xóa cặp cuối
d.clear()                        # rỗng
```

---

## 🔄 Lặp

```python
d = {"a": 1, "b": 2, "c": 3}

# Keys
for k in d:           # mặc định lặp keys
    print(k)
for k in d.keys():
    print(k)

# Values
for v in d.values():
    print(v)

# Items
for k, v in d.items():
    print(f"{k}: {v}")
```

---

## ✨ Dict Comprehension

```python
# Bình phương
{x: x**2 for x in range(5)}     # {0:0, 1:1, 2:4, 3:9, 4:16}

# Đảo key-value
d = {"a": 1, "b": 2}
{v: k for k, v in d.items()}    # {1:'a', 2:'b'}

# Lọc
prices = {"apple": 1, "banana": 2, "cherry": 5}
expensive = {k: v for k, v in prices.items() if v > 1}

# Từ list các tuple
pairs = [("a", 1), ("b", 2), ("c", 3)]
{k: v for k, v in pairs}
```

→ Chi tiết: [[Comprehension]]

---

## 🎁 Merge dict (Python 3.9+)

```python
a = {"x": 1, "y": 2}
b = {"y": 99, "z": 3}

# Operator |
c = a | b                # {'x':1, 'y':99, 'z':3}
a |= b                   # in-place

# Trước Python 3.9
c = {**a, **b}

# .update() — in-place
a.update(b)
```

---

## 🔧 Setdefault

Lấy value, tự thêm key nếu chưa có.

```python
d = {}

# Đếm số lần xuất hiện
words = ["a", "b", "a", "c", "b", "a"]
counts = {}
for w in words:
    counts[w] = counts.get(w, 0) + 1
# Hoặc
for w in words:
    counts.setdefault(w, 0)
    counts[w] += 1

# ✅ Pythonic nhất
from collections import Counter
counts = Counter(words)  # {'a':3, 'b':2, 'c':1}
```

---

## 🌟 collections nâng cao

### `defaultdict` — auto tạo value default

```python
from collections import defaultdict

# Group by
people = [("dev", "An"), ("dev", "Bình"), ("design", "Châu")]
groups = defaultdict(list)
for role, name in people:
    groups[role].append(name)
# {'dev': ['An', 'Bình'], 'design': ['Châu']}
```

### `Counter`

```python
from collections import Counter
c = Counter("abracadabra")
c.most_common(3)         # [('a',5), ('b',2), ('r',2)]
```

### `OrderedDict` (lỗi thời với Python 3.7+)

Vì dict thường đã giữ thứ tự, hiếm khi cần.

---

## 🔑 Key phải hashable

```python
# ✅ OK
{1: "a", "x": 1, (1, 2): "tuple ok"}

# ❌ Lỗi
{[1, 2]: "list không hashable"}
{{"a": 1}: "dict không hashable"}
```

---

## 🌳 Nested dict

```python
users = {
    "u1": {"name": "An", "age": 25},
    "u2": {"name": "Bình", "age": 30},
}

users["u1"]["name"]       # 'An'

# Cập nhật
users["u1"]["age"] = 26

# Pretty print
import json
print(json.dumps(users, indent=2, ensure_ascii=False))
```

---

## ⚠️ Bẫy thường gặp

### View object động

```python
d = {"a": 1, "b": 2}
keys = d.keys()        # view, không phải list
d["c"] = 3
print(keys)            # dict_keys(['a','b','c']) — đã update!

# Cần snapshot:
keys = list(d.keys())
```

### Sửa dict khi đang lặp

```python
# ❌ RuntimeError
for k in d:
    if d[k] == 0:
        del d[k]

# ✅ Đúng
for k in list(d):
    if d[k] == 0:
        del d[k]
```

---

## 💪 Bài tập

1. Đếm tần suất từ trong câu.
2. Đảo key-value.
3. Merge nhiều dict.
4. Tìm key có value lớn nhất.
5. Group list of dict theo field.

---

## 🔗 Liên kết

- [[Set - Tập hợp]]
- [[Comprehension]]
- [[Standard Library]]

#python #dict
