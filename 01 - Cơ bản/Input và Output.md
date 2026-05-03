---
tags:
  - python
  - cơ-bản
  - io
created: 2026-05-03
---

# 📥📤 Input và Output

[[MOC - Học Python|← Trang chủ]]

---

## 📥 input() — Nhận dữ liệu từ người dùng

```python
ten = input("Nhập tên: ")
print(f"Chào {ten}!")
```

> [!warning] input() luôn trả về str
> Cần convert nếu muốn dùng làm số:
> ```python
> tuoi = int(input("Nhập tuổi: "))
> chieu_cao = float(input("Nhập chiều cao: "))
> ```

### Validate input an toàn

```python
while True:
    try:
        tuoi = int(input("Nhập tuổi: "))
        if tuoi < 0:
            print("Tuổi phải > 0")
            continue
        break
    except ValueError:
        print("Vui lòng nhập số!")
```

---

## 📤 print() — In ra màn hình

```python
print("Hello", "World")              # Hello World
print("a", "b", "c", sep="-")        # a-b-c
print("Hello", end=" ")              # không xuống dòng
print("World")                       # Hello World

# In ra file
with open("log.txt", "w") as f:
    print("Log entry", file=f)
```

---

## 🎨 f-string (khuyên dùng)

Python 3.6+, cách nhanh và đẹp nhất để format chuỗi.

```python
ten = "Nhân"
tuoi = 25

# Cơ bản
print(f"Tôi là {ten}, {tuoi} tuổi")

# Biểu thức trong f-string
print(f"Năm sau tôi {tuoi + 1} tuổi")

# Format số
pi = 3.14159
print(f"{pi:.2f}")        # 3.14
print(f"{pi:10.2f}")      # "      3.14" (10 ký tự)
print(f"{1000000:,}")     # 1,000,000
print(f"{0.85:.1%}")      # 85.0%

# Padding
print(f"{'left':<10}|")    # "left      |"
print(f"{'center':^10}|")  # "  center  |"
print(f"{'right':>10}|")   # "     right|"

# Debug (Python 3.8+)
x = 42
print(f"{x=}")  # x=42
```

---

## 🎯 format() và % (cũ)

```python
# .format() — Python 2.6+
"{}: {}".format("name", "Nhân")
"{0} - {1} - {0}".format("a", "b")

# % — Python cũ, không khuyên dùng
"%s is %d years old" % ("Nhân", 25)
```

---

## 📝 In nhiều dòng

```python
# Triple quotes
print("""
Dòng 1
Dòng 2
Dòng 3
""")

# Dùng \n
print("Dòng 1\nDòng 2\nDòng 3")
```

---

## 🌈 Màu sắc trong terminal

### Cách 1: ANSI escape codes

```python
print("\033[91mĐỏ\033[0m")
print("\033[92mXanh lá\033[0m")
print("\033[94mXanh dương\033[0m")
```

### Cách 2: thư viện `rich` (đẹp hơn)

```bash
pip install rich
```

```python
from rich import print
from rich.console import Console

print("[bold red]Lỗi[/bold red] xảy ra!")

console = Console()
console.print("Hello", style="bold magenta")
```

---

## 📂 Đọc/ghi file (tóm tắt)

```python
# Đọc
with open("data.txt", "r", encoding="utf-8") as f:
    noi_dung = f.read()

# Ghi
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("Xin chào")
```

→ Chi tiết tại [[Làm việc với File]]

---

## 💪 Bài tập

1. Tạo form nhập thông tin cá nhân và in ra dạng đẹp.
2. Máy tính: nhập 2 số và phép toán, in kết quả.
3. Đọc nhiều dòng cho đến khi nhập "exit".

---

## 🔗 Liên kết

- [[Biến và Kiểu dữ liệu]]
- [[String - Chuỗi]]
- [[Làm việc với File]]
- [[Xử lý lỗi - Exception]]

#python #cơ-bản
