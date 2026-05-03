---
tags:
  - python
  - debugging
created: 2026-05-03
---

# 🐛 Debugging

[[MOC - Học Python|← Trang chủ]]

---

## 🖨️ print() debugging

Đơn giản nhưng hiệu quả.

```python
print(f"{var=}")           # Python 3.8+: var=value
print(f"DEBUG: {data=}")
```

> [!warning] Đừng để print trong code production
> Dùng `logging` (xem dưới).

---

## 🪵 logging

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)

logger = logging.getLogger(__name__)

logger.debug("Chi tiết: %s", data)
logger.info("User created: %s", user_id)
logger.warning("Slow query: %.2fs", elapsed)
logger.error("Failed: %s", e)
logger.exception("Unexpected error")  # tự log traceback
```

### Log level

```
DEBUG < INFO < WARNING < ERROR < CRITICAL
```

Set level → chỉ log từ level đó trở lên.

---

## 🔍 pdb — Python Debugger

### Đặt breakpoint

```python
def buggy_function(data):
    breakpoint()           # Python 3.7+
    # Tương đương: import pdb; pdb.set_trace()
    result = process(data)
    return result
```

### Lệnh pdb

| Lệnh | Mô tả |
|---|---|
| `n` | Next (next line) |
| `s` | Step into |
| `c` | Continue (chạy đến breakpoint kế) |
| `r` | Return (đến cuối hàm) |
| `q` | Quit |
| `l` | List code xung quanh |
| `p var` | Print biến |
| `pp var` | Pretty print |
| `w` | Where (stack trace) |
| `u` / `d` | Up / Down stack frame |
| `b 42` | Breakpoint dòng 42 |
| `cl 1` | Clear breakpoint |
| `!code` | Chạy Python code |

```
(Pdb) p data
[1, 2, 3]
(Pdb) !data.append(4)
(Pdb) p data
[1, 2, 3, 4]
```

---

## 🎯 IDE debugger

VS Code, PyCharm có UI debugger:
- Click cạnh số dòng để đặt breakpoint
- Watch variable
- Step over / into / out
- Conditional breakpoint
- Debug console

### `.vscode/launch.json` mẫu

```json
{
  "configurations": [
    {
      "name": "Python: Current File",
      "type": "python",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    },
    {
      "name": "Python: pytest",
      "type": "python",
      "request": "launch",
      "module": "pytest",
      "args": ["-v"]
    }
  ]
}
```

---

## 🚨 Traceback

```python
try:
    risky_operation()
except Exception:
    import traceback
    traceback.print_exc()
```

### Đọc traceback

```
Traceback (most recent call last):
  File "main.py", line 10, in <module>
    process(data)
  File "main.py", line 5, in process
    return data["key"]
KeyError: 'key'
```

→ Đọc từ **dưới lên**: lỗi gốc ở dưới cùng.

---

## 🔬 Inspect — kiểm tra runtime

```python
import inspect

def func(a, b, c=10): ...

inspect.signature(func)        # (a, b, c=10)
inspect.getsource(func)
inspect.getfile(func)
inspect.getmembers(obj)
```

---

## 📊 Profiling

### `cProfile`

```python
import cProfile

cProfile.run("expensive_function()")

# Lưu file
cProfile.run("main()", "output.prof")

# Xem
python -m pstats output.prof
```

### `line_profiler`

```bash
pip install line_profiler
```

```python
@profile          # decorator từ line_profiler
def slow():
    ...
```

```bash
kernprof -l -v script.py
```

### Memory profiling

```bash
pip install memory_profiler
```

```python
from memory_profiler import profile

@profile
def expensive():
    big_list = [x for x in range(10**7)]
    return sum(big_list)
```

---

## 🐢 Detect performance issues

```python
import time

start = time.perf_counter()
# code
elapsed = time.perf_counter() - start
print(f"Took {elapsed:.4f}s")

# Decorator
def timing(func):
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__}: {time.perf_counter()-start:.4f}s")
        return result
    return wrapper

@timing
def my_function():
    ...
```

---

## 🔥 ipdb — pdb đẹp hơn

```bash
pip install ipdb
```

```python
import ipdb
ipdb.set_trace()
```

Có syntax highlighting + autocomplete.

---

## 🌐 Debug request HTTP

```python
import logging
import http.client

# Bật debug HTTP
http.client.HTTPConnection.debuglevel = 1
logging.basicConfig(level=logging.DEBUG)

# Hoặc dùng httpx với logging
```

---

## ✅ Checklist khi debug

1. **Đọc kỹ traceback** — lỗi đã nói chuyện gì
2. **Tái hiện** lỗi với input cụ thể
3. **Thu hẹp phạm vi** — comment code dần cho đến khi không lỗi
4. **In/log** trạng thái biến trước/sau điểm nghi ngờ
5. **Đọc docs** thư viện/API
6. **Search Google/StackOverflow** với error message
7. **Hỏi rubber duck** — giải thích to ra cho con vịt

---

## 🎯 Common Bug Sources

| Bug | Nguyên nhân |
|---|---|
| `IndexError` | Index out of range |
| `KeyError` | Dict không có key |
| `TypeError` | Sai kiểu (None, str vs int...) |
| `AttributeError` | Object không có method/attr |
| `NameError` | Biến chưa định nghĩa |
| `ValueError` | Giá trị không hợp lệ |
| `ImportError` | Module/package không tìm thấy |
| `RecursionError` | Đệ quy quá sâu |
| `UnicodeError` | Encoding sai |

---

## 💪 Bài tập

1. Dùng pdb tìm bug trong code đệ quy.
2. Profile hàm chậm và tối ưu.
3. Debug API call thất bại với logging.
4. Tìm memory leak trong vòng lặp.

---

## 🔗 Liên kết

- [[Xử lý lỗi - Exception]]
- [[Testing với pytest]]
- [[Best Practices]]

#python #debugging
