---
tags:
  - python
  - cơ-bản
  - operators
created: 2026-05-03
---

# ➕ Toán tử trong Python

[[MOC - Học Python|← Trang chủ]]

---

## 🧮 Toán tử số học

| Toán tử | Mô tả | Ví dụ | Kết quả |
|---|---|---|---|
| `+` | Cộng | `5 + 3` | `8` |
| `-` | Trừ | `5 - 3` | `2` |
| `*` | Nhân | `5 * 3` | `15` |
| `/` | Chia (float) | `5 / 2` | `2.5` |
| `//` | Chia lấy nguyên | `5 // 2` | `2` |
| `%` | Chia lấy dư | `5 % 2` | `1` |
| `**` | Lũy thừa | `2 ** 10` | `1024` |

---

## 🔍 Toán tử so sánh

Trả về `True` hoặc `False`.

| Toán tử | Ví dụ |
|---|---|
| `==` | `5 == 5` → `True` |
| `!=` | `5 != 3` → `True` |
| `>` | `5 > 3` → `True` |
| `<` | `5 < 3` → `False` |
| `>=` | `5 >= 5` → `True` |
| `<=` | `5 <= 4` → `False` |

> [!tip] Chuỗi so sánh
> Python cho phép viết gọn:
> ```python
> 1 < x < 10  # tương đương 1 < x and x < 10
> ```

---

## 🧠 Toán tử logic

| Toán tử | Mô tả | Ví dụ |
|---|---|---|
| `and` | Và | `True and False` → `False` |
| `or` | Hoặc | `True or False` → `True` |
| `not` | Phủ định | `not True` → `False` |

### Short-circuit evaluation

```python
x = 0
# Không lỗi vì 'and' dừng lại khi x là 0
result = x != 0 and 10 / x > 1
```

---

## 🪙 Toán tử gán

| Toán tử | Tương đương |
|---|---|
| `x = 5` | gán |
| `x += 3` | `x = x + 3` |
| `x -= 3` | `x = x - 3` |
| `x *= 3` | `x = x * 3` |
| `x /= 3` | `x = x / 3` |
| `x //= 3` | `x = x // 3` |
| `x %= 3` | `x = x % 3` |
| `x **= 3` | `x = x ** 3` |

### Walrus operator `:=` (Python 3.8+)

Gán giá trị ngay trong biểu thức:

```python
# Trước
data = input("Nhập: ")
while data != "quit":
    print(data)
    data = input("Nhập: ")

# Sau (Pythonic)
while (data := input("Nhập: ")) != "quit":
    print(data)
```

---

## 🔢 Toán tử bitwise

| Toán tử | Mô tả | Ví dụ |
|---|---|---|
| `&` | AND bit | `5 & 3` → `1` |
| `\|` | OR bit | `5 \| 3` → `7` |
| `^` | XOR bit | `5 ^ 3` → `6` |
| `~` | NOT bit | `~5` → `-6` |
| `<<` | Dịch trái | `5 << 1` → `10` |
| `>>` | Dịch phải | `5 >> 1` → `2` |

---

## 🆔 Toán tử identity

`is` / `is not` so sánh **danh tính** (cùng object trong bộ nhớ).

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

a == b   # True (cùng giá trị)
a is b   # False (khác object)
a is c   # True (cùng object)

x = None
x is None     # ✅ Đúng cách kiểm tra None
x == None     # ❌ Không khuyên dùng
```

---

## 📦 Toán tử membership

`in` / `not in` kiểm tra phần tử có trong collection.

```python
"a" in "apple"           # True
3 in [1, 2, 3]           # True
"key" in {"key": "val"}  # True
5 not in [1, 2, 3]       # True
```

---

## 📊 Thứ tự ưu tiên (cao → thấp)

1. `**` (lũy thừa)
2. `+x`, `-x`, `~x` (đơn nguyên)
3. `*`, `/`, `//`, `%`
4. `+`, `-`
5. `<<`, `>>`
6. `&`
7. `^`
8. `|`
9. `==`, `!=`, `<`, `>`, `<=`, `>=`, `is`, `in`
10. `not`
11. `and`
12. `or`

> [!tip] Khi nghi ngờ
> Dùng dấu ngoặc `()` để rõ ràng hơn là dựa vào thứ tự ưu tiên.

---

## 💪 Bài tập

1. Kiểm tra số chẵn/lẻ.
2. Tính BMI: `BMI = cân nặng / chiều cao²`.
3. Kiểm tra năm nhuận: chia hết cho 4 và (không chia hết cho 100 hoặc chia hết cho 400).

---

## 🔗 Liên kết

- [[Biến và Kiểu dữ liệu]]
- [[Câu lệnh điều kiện]]

#python #cơ-bản
