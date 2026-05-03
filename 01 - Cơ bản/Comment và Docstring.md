---
tags:
  - python
  - cơ-bản
  - docs
created: 2026-05-03
---

# 💬 Comment và Docstring

[[MOC - Học Python|← Trang chủ]]

---

## 💬 Comment

### Single-line

```python
# Đây là comment một dòng
x = 5  # Có thể đặt sau code
```

### Multi-line (dùng nhiều dòng `#`)

```python
# Đây là comment nhiều dòng
# Mỗi dòng bắt đầu bằng #
# Đây là cách chuẩn Python
```

> [!warning] Triple-quote KHÔNG phải comment
> ```python
> """
> Đây thực ra là string literal,
> không phải comment.
> """
> ```
> Tuy nhiên Python không xử lý nó nếu không gán cho biến → nhiều người dùng như comment, nhưng không khuyên.

---

## 📜 Docstring

Docstring là chuỗi tài liệu nằm **ngay sau** định nghĩa module/class/function.

```python
def tinh_tong(a: int, b: int) -> int:
    """Tính tổng hai số nguyên.

    Args:
        a: Số nguyên thứ nhất
        b: Số nguyên thứ hai

    Returns:
        Tổng của a và b

    Raises:
        TypeError: Nếu a hoặc b không phải int
    """
    return a + b
```

### Truy cập docstring

```python
print(tinh_tong.__doc__)
help(tinh_tong)
```

---

## 📋 Phong cách Docstring

### Google style (phổ biến nhất)

```python
def divide(a: float, b: float) -> float:
    """Chia hai số.

    Args:
        a: Số bị chia.
        b: Số chia.

    Returns:
        Thương của a và b.

    Raises:
        ZeroDivisionError: Nếu b = 0.
    """
    return a / b
```

### NumPy style

```python
def divide(a, b):
    """
    Chia hai số.

    Parameters
    ----------
    a : float
        Số bị chia.
    b : float
        Số chia.

    Returns
    -------
    float
        Thương của a và b.
    """
    return a / b
```

### Sphinx/reStructuredText style

```python
def divide(a, b):
    """Chia hai số.

    :param a: Số bị chia
    :param b: Số chia
    :returns: Thương của a và b
    :raises ZeroDivisionError: Nếu b = 0
    """
    return a / b
```

---

## ✅ Quy tắc viết comment tốt

### ✅ Nên

```python
# Workaround cho bug #1234 trong thư viện X
# Sẽ xóa khi nâng cấp lên v2.0+
data = fix_data(raw)

# Tính khoảng cách Haversine (km)
distance = haversine(p1, p2)
```

### ❌ Không nên

```python
# Tăng x lên 1   ← thừa, code đã rõ
x += 1

# Hàm tính tổng   ← nên dùng docstring
def sum(a, b):
    return a + b

# Comment lỗi thời, không match code thực tế
def get_users():     # Lấy products  ← SAI
    return User.all()
```

> [!tip] Quy tắc vàng
> **Code nói "WHAT", comment nói "WHY".**
> Nếu phải giải thích "code này làm gì" → có thể refactor cho dễ đọc hơn thay vì thêm comment.

---

## 🏷️ Các tag thường gặp

```python
# TODO: Cần thêm validation
# FIXME: Bug khi input rỗng
# HACK: Workaround tạm thời
# NOTE: Lưu ý đặc biệt
# XXX: Cảnh báo nguy hiểm
```

IDE thường highlight các tag này.

---

## 📚 Tools tự động sinh docs

- **Sphinx** — chuẩn cho Python
- **MkDocs** + `mkdocstrings` — Markdown-friendly
- **pdoc** — đơn giản, tự động

```bash
pip install pdoc
pdoc your_module
```

---

## 🔗 Liên kết

- [[Hàm - Function]]
- [[Type Hints]]
- [[Best Practices]]

#python #docs
