---
tags:
  - python
  - exception
  - error-handling
created: 2026-05-03
---

# 🛡️ Xử lý lỗi - Exception

[[MOC - Học Python|← Trang chủ]]

---

## 🎬 try / except

```python
try:
    x = int(input("Số: "))
    print(10 / x)
except ValueError:
    print("Vui lòng nhập số")
except ZeroDivisionError:
    print("Không chia cho 0!")
except Exception as e:
    print(f"Lỗi khác: {e}")
```

---

## 🌟 Cú pháp đầy đủ

```python
try:
    # Code có thể lỗi
    risky_operation()
except SpecificError as e:
    # Bắt lỗi cụ thể
    print(f"Lỗi: {e}")
except (TypeError, ValueError) as e:
    # Bắt nhiều loại
    print(f"Type/Value error: {e}")
else:
    # Chạy NẾU không có exception
    print("OK")
finally:
    # Luôn chạy (cleanup)
    print("Done")
```

---

## 🌳 Cây Exception

```
BaseException
 ├── SystemExit
 ├── KeyboardInterrupt
 └── Exception
      ├── ArithmeticError
      │    ├── ZeroDivisionError
      │    └── OverflowError
      ├── LookupError
      │    ├── IndexError
      │    └── KeyError
      ├── TypeError
      ├── ValueError
      ├── AttributeError
      ├── FileNotFoundError
      ├── IOError / OSError
      ├── ImportError
      ├── StopIteration
      └── ...
```

> [!tip] Bắt cụ thể, không bắt rộng
> ```python
> # ❌ Tránh
> except Exception:
>     pass
> 
> # ✅ Đúng
> except FileNotFoundError as e:
>     log.warning(f"File missing: {e}")
> ```

---

## 🚨 raise — ném lỗi

```python
def chia(a, b):
    if b == 0:
        raise ValueError("b không được = 0")
    return a / b

# Re-raise
try:
    risky()
except SpecificError:
    log.error("Có lỗi")
    raise  # ném lại lỗi gốc

# Raise from (chain exception)
try:
    parse(data)
except ValueError as e:
    raise RuntimeError("Parse failed") from e
```

---

## 🎨 Custom Exception

```python
class AppError(Exception):
    """Base exception cho ứng dụng."""

class UserNotFoundError(AppError):
    """Không tìm thấy user."""
    def __init__(self, user_id):
        self.user_id = user_id
        super().__init__(f"User {user_id} không tồn tại")

class InvalidEmailError(AppError):
    pass

# Sử dụng
def get_user(uid):
    user = db.find(uid)
    if not user:
        raise UserNotFoundError(uid)
    return user

try:
    get_user(123)
except UserNotFoundError as e:
    print(e.user_id, e)
except AppError:
    print("Lỗi app khác")
```

---

## 🔁 EAFP vs LBYL

Python ưa "**Easier to Ask Forgiveness than Permission**".

```python
# LBYL (Look Before You Leap)
if "key" in d:
    val = d["key"]

# EAFP (Pythonic)
try:
    val = d["key"]
except KeyError:
    val = None

# Nhưng vẫn có giải pháp đẹp hơn:
val = d.get("key")
```

---

## 🎯 Best Practices

### 1. Bắt lỗi cụ thể

```python
# ❌
except:
    pass

# ❌
except Exception:
    pass

# ✅
except (FileNotFoundError, PermissionError) as e:
    logger.error(f"File issue: {e}")
```

### 2. Đừng nuốt lỗi

```python
# ❌ Lỗi biến mất, debug đau khổ
try:
    do_something()
except:
    pass

# ✅
try:
    do_something()
except SpecificError as e:
    logger.exception("Failed: %s", e)
    raise
```

### 3. Cleanup với context manager

```python
# ❌ Phức tạp
f = open("file.txt")
try:
    data = f.read()
finally:
    f.close()

# ✅ Pythonic
with open("file.txt") as f:
    data = f.read()
```

→ Chi tiết: [[Context Manager]]

### 4. Error message tốt

```python
# ❌
raise ValueError()

# ✅
raise ValueError(f"Age must be 0-150, got {age}")
```

### 5. Logging

```python
import logging
logger = logging.getLogger(__name__)

try:
    risky()
except Exception as e:
    logger.exception("Unexpected error")  # tự động log traceback
    raise
```

---

## 🧪 assert

Dùng cho **invariant** (điều kiện phải đúng), KHÔNG dùng cho input validation.

```python
def calculate(items):
    assert len(items) > 0, "items phải không rỗng"
    # ...
```

> [!warning] Assert có thể bị tắt
> Khi chạy `python -O script.py`, assert bị bỏ qua. Đừng dùng assert để bảo mật.

---

## 🎁 contextlib.suppress

Bỏ qua exception cụ thể.

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove("temp.txt")  # Không lỗi nếu file không tồn tại
```

---

## 💪 Bài tập

1. Hàm nhập số nguyên với retry khi lỗi.
2. Đọc file JSON, xử lý lỗi parse.
3. Tạo custom exception cho hệ thống user.
4. Wrapper retry: thử lại N lần khi thất bại.

```python
def retry(times=3):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for i in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if i == times - 1:
                        raise
                    print(f"Retry {i+1}: {e}")
        return wrapper
    return decorator
```

---

## 🔗 Liên kết

- [[Câu lệnh điều kiện]]
- [[Context Manager]]
- [[Hàm - Function]]
- [[Decorator]]

#python #error-handling
