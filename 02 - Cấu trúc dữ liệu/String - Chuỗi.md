---
tags:
  - python
  - data-structure
  - string
created: 2026-05-03
---

# 🔤 String - Chuỗi

[[MOC - Học Python|← Trang chủ]]

---

## 🎬 Khai báo chuỗi

```python
s1 = 'Single quotes'
s2 = "Double quotes"
s3 = '''Triple
nhiều dòng'''
s4 = "Có 'nháy đơn' bên trong"

# Raw string (không xử lý \)
path = r"C:\Users\Nhân\Documents"

# Byte string
b = b"bytes"

# F-string
ten = "Nhân"
greeting = f"Xin chào, {ten}"
```

---

## 🧩 Truy cập & Slicing

```python
s = "Python"

s[0]       # 'P'
s[-1]      # 'n'
s[0:3]     # 'Pyt'
s[::-1]    # 'nohtyP' — đảo ngược
s[::2]     # 'Pto'
len(s)     # 6
```

> [!info] Chuỗi là **immutable**
> Không thể thay đổi từng ký tự:
> ```python
> s[0] = "X"  # ❌ TypeError
> ```

---

## 🔧 Method thường dùng

### Biến đổi case

```python
"hello".upper()         # 'HELLO'
"HELLO".lower()         # 'hello'
"hello world".title()   # 'Hello World'
"Hello".swapcase()      # 'hELLO'
"hello".capitalize()    # 'Hello'
```

### Kiểm tra

```python
"abc123".isalnum()    # True
"abc".isalpha()       # True
"123".isdigit()       # True
"abc".islower()       # True
"   ".isspace()       # True
"hello".startswith("he")  # True
"hello".endswith("lo")    # True
```

### Tìm kiếm

```python
s = "Học Python rất vui"

s.find("Python")     # 4 (vị trí, -1 nếu không có)
s.index("Python")    # 4 (raise ValueError nếu không có)
s.count("o")         # 2
"Python" in s        # True
```

### Cắt khoảng trắng

```python
"  hello  ".strip()    # 'hello'
"  hello  ".lstrip()   # 'hello  '
"  hello  ".rstrip()   # '  hello'
"###abc###".strip("#") # 'abc'
```

### Thay thế

```python
"hello world".replace("world", "Python")  # 'hello Python'
"a,b,c".replace(",", "-", 1)              # 'a-b,c' (max 1)
```

### Split & Join

```python
"a,b,c".split(",")        # ['a', 'b', 'c']
"line1\nline2".splitlines()  # ['line1', 'line2']
"-".join(["a", "b", "c"]) # 'a-b-c'

# Đếm dòng
text = "L1\nL2\nL3"
len(text.splitlines())    # 3
```

---

## 🎨 Format chuỗi

### F-string (khuyên dùng)

```python
name = "Nhân"
age = 25

f"{name} - {age}"           # 'Nhân - 25'
f"{age:03d}"                # '025'
f"{3.14159:.2f}"            # '3.14'
f"{1234567:,}"              # '1,234,567'
f"{0.85:.1%}"               # '85.0%'
f"{name:<10}|"              # 'Nhân      |'
f"{name:>10}|"              # '      Nhân|'
f"{name:^10}|"              # '   Nhân   |'
f"{'-':*^20}"               # '*********-**********'
```

### .format()

```python
"{} is {}".format("Nhân", 25)
"{0} - {1} - {0}".format("a", "b")
"{name} is {age}".format(name="Nhân", age=25)
```

---

## 🔤 Escape characters

| Ký tự | Nghĩa |
|---|---|
| `\n` | Xuống dòng |
| `\t` | Tab |
| `\\` | Dấu `\` |
| `\'` | Dấu `'` |
| `\"` | Dấu `"` |
| `é` | Unicode (é) |

```python
print("Line 1\nLine 2")
print("Path: C:\\Users")     # Hoặc r"C:\Users"
```

---

## 🔬 Encoding

```python
s = "Xin chào"
b = s.encode("utf-8")   # bytes
s2 = b.decode("utf-8")  # str
```

> [!warning] UTF-8 là chuẩn
> Luôn dùng `encoding="utf-8"` khi đọc/ghi file để tránh lỗi với tiếng Việt.

---

## ⚡ Tips Pythonic

```python
# Đảo chuỗi
"hello"[::-1]

# Kiểm tra palindrome
def is_palindrome(s: str) -> bool:
    return s == s[::-1]

# Đếm ký tự
from collections import Counter
Counter("abracadabra")

# Loại bỏ trùng giữ thứ tự
"".join(dict.fromkeys("abracadabra"))  # 'abrcd'

# Multiline đẹp
text = (
    "Dòng 1 "
    "Dòng 2 "
    "Dòng 3"
)
```

---

## 💪 Bài tập

1. Đếm số nguyên âm trong chuỗi.
2. Kiểm tra palindrome bỏ qua hoa thường + dấu cách.
3. Đảo thứ tự các từ trong câu.
4. Thay thế tất cả nguyên âm bằng `*`.

---

## 🔗 Liên kết

- [[Biến và Kiểu dữ liệu]]
- [[Regular Expression]]
- [[List - Danh sách]]

#python #string
