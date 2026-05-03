---
tags:
  - python
  - advanced
  - context-manager
created: 2026-05-03
---

# 🔧 Context Manager

[[MOC - Học Python|← Trang chủ]]

> [!info] Context Manager là gì?
> Cơ chế **tự động setup/cleanup** tài nguyên qua câu lệnh `with`. Đảm bảo cleanup ngay cả khi có exception.

---

## 🎬 Cú pháp `with`

```python
# Mở file (ví dụ điển hình)
with open("file.txt") as f:
    data = f.read()
# File tự đóng — kể cả khi đọc bị lỗi

# Tương đương an toàn với:
f = open("file.txt")
try:
    data = f.read()
finally:
    f.close()
```

---

## 🪄 Tạo bằng class — `__enter__` / `__exit__`

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self                       # giá trị trả về cho `as`

    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.perf_counter() - self.start
        print(f"Mất {elapsed:.4f}s")
        return False                      # True → nuốt exception

with Timer() as t:
    time.sleep(1)
# Mất 1.0023s
```

### Tham số của `__exit__`

| Tham số | Ý nghĩa |
|---|---|
| `exc_type` | Class exception (None nếu không lỗi) |
| `exc_val` | Instance exception |
| `exc_tb` | Traceback object |
| return `True` | Nuốt exception |
| return `False`/None | Để exception lan |

---

## ✨ Tạo bằng `@contextmanager`

Cách đơn giản hơn, dùng generator.

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.perf_counter()
    try:
        yield                    # đây là điểm vào "with block"
    finally:
        elapsed = time.perf_counter() - start
        print(f"Mất {elapsed:.4f}s")

with timer():
    time.sleep(1)
```

### Trả giá trị qua `yield`

```python
@contextmanager
def open_with_log(path):
    print(f"Mở {path}")
    f = open(path)
    try:
        yield f
    finally:
        f.close()
        print(f"Đóng {path}")

with open_with_log("file.txt") as f:
    print(f.read())
```

---

## 🌟 Use case

### 1. Kết nối DB

```python
@contextmanager
def db_session():
    session = SessionLocal()
    try:
        yield session
        session.commit()
    except:
        session.rollback()
        raise
    finally:
        session.close()

with db_session() as db:
    db.add(user)
```

### 2. Lock

```python
import threading

lock = threading.Lock()

with lock:        # tự acquire/release
    critical_section()
```

### 3. Đổi thư mục tạm

```python
import os
from contextlib import contextmanager

@contextmanager
def chdir(path):
    old = os.getcwd()
    os.chdir(path)
    try:
        yield
    finally:
        os.chdir(old)

with chdir("/tmp"):
    print(os.getcwd())   # /tmp
print(os.getcwd())       # về thư mục cũ
```

### 4. Mock thời gian (testing)

```python
@contextmanager
def freeze_time(value):
    import datetime
    original = datetime.datetime.now
    datetime.datetime.now = lambda: value
    try:
        yield
    finally:
        datetime.datetime.now = original
```

---

## 🧰 contextlib utilities

### `suppress` — bỏ qua exception cụ thể

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove("temp.txt")
```

### `redirect_stdout` / `redirect_stderr`

```python
from contextlib import redirect_stdout
from io import StringIO

buffer = StringIO()
with redirect_stdout(buffer):
    print("Hello")    # đi vào buffer

captured = buffer.getvalue()
```

### `closing` — gọi `.close()` cho object không hỗ trợ `with`

```python
from contextlib import closing
from urllib.request import urlopen

with closing(urlopen("https://example.com")) as page:
    data = page.read()
```

### `ExitStack` — nhiều context động

```python
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in file_list]
    # Tất cả files sẽ được đóng khi thoát with
```

---

## 🎁 Nhiều context cùng lúc

```python
# Python 3.10+
with (
    open("a.txt") as a,
    open("b.txt") as b,
):
    process(a, b)

# Cách cũ
with open("a.txt") as a, open("b.txt") as b:
    process(a, b)
```

---

## 💪 Bài tập

1. Context manager `Timer` đo thời gian execution.
2. Context manager `tempdir` tạo & xóa thư mục tạm.
3. Context manager `transaction` — auto rollback khi lỗi.
4. Context manager class lock counter (tăng số đếm khi vào, giảm khi ra).

---

## 🔗 Liên kết

- [[Xử lý lỗi - Exception]]
- [[Làm việc với File]]
- [[Magic Methods]]
- [[Generator]]

#python #context-manager
