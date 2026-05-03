---
tags:
  - python
  - cơ-bản
  - control-flow
created: 2026-05-03
---

# 🔀 Câu lệnh điều kiện

[[MOC - Học Python|← Trang chủ]]

---

## 🎯 if / elif / else

```python
diem = 8.5

if diem >= 9:
    xep_loai = "Xuất sắc"
elif diem >= 7:
    xep_loai = "Khá"
elif diem >= 5:
    xep_loai = "Trung bình"
else:
    xep_loai = "Yếu"

print(xep_loai)  # Khá
```

> [!warning] Quy tắc
> - **Indent (thụt đầu dòng) 4 spaces** — bắt buộc
> - Dùng `:` cuối mỗi dòng `if/elif/else`
> - `elif` viết gọn của `else if`

---

## ⚡ Conditional Expression (Ternary)

```python
# Thay vì:
if x > 0:
    dau = "+"
else:
    dau = "-"

# Viết gọn:
dau = "+" if x > 0 else "-"
```

---

## 🎭 Match / Case (Python 3.10+)

Tương tự `switch` của các ngôn ngữ khác nhưng mạnh hơn nhiều.

```python
def xu_ly_lenh(lenh):
    match lenh:
        case "start":
            return "Bắt đầu"
        case "stop" | "exit":
            return "Dừng lại"
        case "help":
            return "Hỗ trợ"
        case _:
            return "Lệnh không hợp lệ"
```

### Pattern matching nâng cao

```python
match diem:
    case int() if diem >= 9:
        print("Xuất sắc")
    case int() if 7 <= diem < 9:
        print("Khá")
    case _:
        print("Khác")

# Match với cấu trúc
match user:
    case {"name": str(name), "age": int(age)}:
        print(f"{name} - {age} tuổi")
    case [first, *rest]:
        print(f"List, đầu: {first}")
```

---

## 🧠 Truthy & Falsy

Python coi các giá trị sau là `False`:

```python
False
None
0, 0.0, 0j
"", [], {}, set(), ()
```

Mọi giá trị khác là `True`.

```python
ds = []
if ds:                 # ❌ Không vào (list rỗng)
    print("Có data")

ten = "Nhân"
if ten:                # ✅ Vào (chuỗi không rỗng)
    print(f"Chào {ten}")
```

---

## ❌ Tránh chống chỉ định

### So sánh với None

```python
# ❌ Sai
if x == None:
    ...

# ✅ Đúng
if x is None:
    ...
```

### So sánh với True/False

```python
# ❌ Sai
if active == True:
    ...

# ✅ Đúng
if active:
    ...
```

### Lồng quá sâu

```python
# ❌ Khó đọc
if user:
    if user.is_active:
        if user.has_permission:
            do_something()

# ✅ Early return
if not user:
    return
if not user.is_active:
    return
if not user.has_permission:
    return
do_something()
```

---

## 💪 Bài tập

1. Nhập 3 số, in ra số lớn nhất.
2. Phân loại tam giác (đều, cân, vuông, thường) từ 3 cạnh.
3. Tính tiền điện theo bậc thang giá.

---

## 🔗 Liên kết

- [[Toán tử]]
- [[Vòng lặp]]
- [[Xử lý lỗi - Exception]]

#python #cơ-bản
