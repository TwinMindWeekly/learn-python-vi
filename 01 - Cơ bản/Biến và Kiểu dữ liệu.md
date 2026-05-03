---
tags:
  - python
  - cơ-bản
  - variables
created: 2026-05-03
status: 📚 Cần học
---

# 🔤 Biến và Kiểu dữ liệu

[[MOC - Học Python|← Trang chủ]]

> [!info] Mục tiêu
> - Hiểu cách khai báo biến trong Python
> - Nắm các kiểu dữ liệu cơ bản
> - Biết cách chuyển đổi kiểu (type casting)

---

## 📝 Khai báo biến

Python là **dynamic typing** — không cần khai báo kiểu trước.

```python
ten = "Nhân"          # str
tuoi = 25             # int
chieu_cao = 1.75      # float
da_di_lam = True      # bool
```

> [!warning] Quy tắc đặt tên
> - Bắt đầu bằng chữ cái hoặc `_`
> - Không chứa dấu cách, ký tự đặc biệt
> - Phân biệt hoa-thường: `name` ≠ `Name`
> - Dùng `snake_case` cho biến/hàm
> - Dùng `UPPER_CASE` cho hằng số

---

## 🎨 Các kiểu dữ liệu cơ bản

| Kiểu | Mô tả | Ví dụ |
|---|---|---|
| `int` | Số nguyên | `42`, `-7`, `0` |
| `float` | Số thực | `3.14`, `-0.5`, `2e10` |
| `complex` | Số phức | `2+3j` |
| `str` | Chuỗi | `"hello"`, `'world'` |
| `bool` | Boolean | `True`, `False` |
| `NoneType` | Không có giá trị | `None` |
| `list` | Danh sách | `[1, 2, 3]` |
| `tuple` | Bộ bất biến | `(1, 2, 3)` |
| `dict` | Từ điển | `{"key": "value"}` |
| `set` | Tập hợp | `{1, 2, 3}` |

---

## 🔍 Kiểm tra kiểu

```python
x = 42
print(type(x))           # <class 'int'>
print(isinstance(x, int)) # True
```

---

## 🔄 Type Casting (Chuyển đổi kiểu)

```python
# str → int
tuoi_str = "25"
tuoi = int(tuoi_str)     # 25

# int → str
so = 100
chuoi = str(so)          # "100"

# str → float
gia_tri = float("3.14")  # 3.14

# int → bool
bool(0)    # False
bool(1)    # True
bool(-5)   # True (mọi số khác 0 đều là True)

# str → bool
bool("")       # False
bool("hello")  # True
```

> [!warning] Lưu ý
> Không phải mọi chuyển đổi đều thành công:
> ```python
> int("abc")  # ❌ ValueError
> int("3.14") # ❌ ValueError → phải dùng int(float("3.14"))
> ```

---

## 🔢 Số nguyên & số thực

```python
# Phép chia
10 / 3   # 3.3333... (float)
10 // 3  # 3 (chia lấy nguyên)
10 % 3   # 1 (chia lấy dư)
2 ** 10  # 1024 (lũy thừa)

# Số rất lớn không bị tràn
big = 2 ** 100  # 1267650600228229401496703205376
```

---

## 📌 Hằng số (Constants)

Python không có hằng số thật sự, dùng quy ước viết hoa:

```python
PI = 3.14159
MAX_USERS = 100
API_URL = "https://api.example.com"
```

Với type hint chặt chẽ hơn:

```python
from typing import Final

PI: Final = 3.14159
```

---

## 🎯 Type Hints (gợi ý kiểu)

> [!tip] Khuyên dùng từ Python 3.10+
> Type hints giúp IDE và đồng đội hiểu code hơn, không ảnh hưởng runtime.

```python
ten: str = "Nhân"
tuoi: int = 25
chieu_cao: float = 1.75
ban_be: list[str] = ["An", "Bình"]
```

→ Xem chi tiết: [[Type Hints]]

---

## 💪 Bài tập

1. Viết chương trình nhận vào tên và tuổi, in ra `"Xin chào {tên}, bạn {tuổi} tuổi"`.
2. Tính diện tích hình tròn từ bán kính người dùng nhập.
3. Chuyển đổi nhiệt độ từ °C sang °F: `F = C * 9/5 + 32`.
4. Hoán đổi giá trị 2 biến không dùng biến tạm.

```python
# Gợi ý câu 4
a, b = 1, 2
a, b = b, a  # Pythonic!
```

---

## 🔗 Liên kết

- [[Toán tử]]
- [[Input và Output]]
- [[String - Chuỗi]]
- [[Type Hints]]

#python #cơ-bản
