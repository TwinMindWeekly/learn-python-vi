---
tags:
  - python
  - file
  - io
created: 2026-05-03
---

# 📂 Làm việc với File

[[MOC - Học Python|← Trang chủ]]

---

## 📖 Mở file: `open()`

```python
file = open("data.txt", mode="r", encoding="utf-8")
content = file.read()
file.close()  # ⚠️ Đừng quên!
```

### Mode

| Mode | Mô tả |
|---|---|
| `r` | Đọc (mặc định) |
| `w` | Ghi (xóa nội dung cũ) |
| `a` | Append (thêm vào cuối) |
| `x` | Tạo mới (lỗi nếu đã tồn tại) |
| `b` | Binary (vd: `rb`, `wb`) |
| `+` | Đọc + ghi (vd: `r+`, `w+`) |

---

## ✅ Cách Pythonic: `with`

Tự động đóng file kể cả khi có lỗi.

```python
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
# File tự đóng ở đây
```

> [!warning] Luôn dùng `encoding="utf-8"`
> Tránh lỗi với tiếng Việt và emoji.

---

## 📥 Đọc file

```python
with open("data.txt", "r", encoding="utf-8") as f:
    # Đọc tất cả
    content = f.read()

    # Đọc từng dòng → list
    lines = f.readlines()

    # Đọc từng dòng (lazy, tiết kiệm RAM)
    for line in f:
        print(line.strip())
```

### Đọc file lớn

```python
with open("big.txt", "r") as f:
    for line in f:           # ✅ Lazy, không load hết
        process(line)

# Đọc theo chunk
with open("big.bin", "rb") as f:
    while chunk := f.read(8192):
        process(chunk)
```

---

## 📤 Ghi file

```python
# Ghi đè
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("Dòng 1\n")
    f.write("Dòng 2\n")

# Ghi nhiều dòng
lines = ["a\n", "b\n", "c\n"]
with open("out.txt", "w") as f:
    f.writelines(lines)

# Append
with open("log.txt", "a") as f:
    f.write(f"{datetime.now()}: event\n")
```

---

## 📊 JSON

```python
import json

# Đọc
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)

# Ghi (đẹp + Unicode)
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

# String → dict
d = json.loads('{"name": "Nhân"}')

# Dict → string
s = json.dumps(d, ensure_ascii=False, indent=2)
```

> [!tip] `ensure_ascii=False`
> Để giữ nguyên tiếng Việt, không escape thành `\u...`.

---

## 📋 CSV

```python
import csv

# Đọc
with open("data.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)        # bỏ header
    for row in reader:
        print(row)

# Đọc dạng dict (dễ hơn)
with open("data.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["age"])

# Ghi
with open("out.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "age"])
    writer.writerows([("An", 25), ("Bình", 30)])

# Ghi từ dict
with open("out.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "An", "age": 25})
```

> [!warning] `newline=""` khi ghi CSV trên Windows
> Tránh xuất hiện dòng trống giữa các row.

---

## 📁 pathlib (modern, khuyên dùng)

Thay thế `os.path` với API hướng đối tượng.

```python
from pathlib import Path

p = Path("data") / "users.txt"
# Path('data/users.txt')

# Thuộc tính
p.name        # 'users.txt'
p.stem        # 'users'
p.suffix      # '.txt'
p.parent      # Path('data')

# Kiểm tra
p.exists()
p.is_file()
p.is_dir()

# Đọc/ghi nhanh
text = p.read_text(encoding="utf-8")
p.write_text("Hello", encoding="utf-8")
data = p.read_bytes()
p.write_bytes(data)

# Lấy file trong thư mục
folder = Path("data")
for f in folder.iterdir():
    print(f)

# Glob
list(folder.glob("*.txt"))           # tất cả .txt
list(folder.rglob("*.py"))           # đệ quy

# Tạo thư mục
Path("logs").mkdir(parents=True, exist_ok=True)

# Xóa
p.unlink()                           # xóa file
Path("empty_dir").rmdir()           # xóa thư mục rỗng
```

---

## 🗂️ os & shutil

```python
import os, shutil

# Liệt kê
os.listdir(".")

# Đổi tên / di chuyển
os.rename("old.txt", "new.txt")
shutil.move("a.txt", "folder/")

# Copy
shutil.copy("source.txt", "dest.txt")
shutil.copytree("src_folder", "dest_folder")

# Xóa
os.remove("file.txt")
shutil.rmtree("folder")  # ⚠️ Xóa thư mục + nội dung

# Path
os.getcwd()                          # current dir
os.chdir("/path")
os.path.join("a", "b", "c.txt")     # 'a/b/c.txt'
```

---

## 🗜️ Compression

```python
import zipfile

# Đọc zip
with zipfile.ZipFile("data.zip", "r") as z:
    z.extractall("output/")
    print(z.namelist())

# Tạo zip
with zipfile.ZipFile("out.zip", "w", zipfile.ZIP_DEFLATED) as z:
    z.write("file1.txt")
    z.write("file2.txt")

# tarfile cho .tar.gz
import tarfile
with tarfile.open("archive.tar.gz", "w:gz") as tar:
    tar.add("folder")
```

---

## 🧵 Pickle (serialize Python object)

```python
import pickle

data = {"users": [1, 2, 3], "config": {...}}

# Lưu
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)

# Tải
with open("data.pkl", "rb") as f:
    data = pickle.load(f)
```

> [!warning] Bảo mật
> Không bao giờ unpickle file từ nguồn không tin cậy → RCE!

---

## 💪 Bài tập

1. Đọc file CSV và tính trung bình cột số.
2. Ghi log có timestamp vào file.
3. Đếm số dòng / từ / ký tự trong file lớn.
4. Tải JSON từ URL, lọc và lưu lại.
5. Backup thư mục bằng zip.

---

## 🔗 Liên kết

- [[Input và Output]]
- [[Xử lý lỗi - Exception]]
- [[Context Manager]]
- [[Standard Library]]

#python #file
