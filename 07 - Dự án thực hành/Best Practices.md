---
tags:
  - python
  - best-practices
  - pythonic
created: 2026-05-03
---

# ✨ Best Practices

[[MOC - Học Python|← Trang chủ]]

---

## 📜 PEP 8 — Style Guide

### Indentation

```python
# 4 spaces, KHÔNG dùng tab
def func():
    if True:
        do()
```

### Line length

- Code: 79 (PEP 8) hoặc 88 (Black) hoặc 100-120 (modern)
- Chọn 1 và đồng nhất trong dự án

### Naming

```python
# snake_case cho biến/hàm
user_name, calculate_total()

# PascalCase cho class
class UserAccount: ...

# UPPER_CASE cho hằng
MAX_RETRIES = 3

# _leading_underscore cho protected
self._internal

# __double_underscore cho private (name mangling)
self.__pin

# _trailing_underscore tránh xung đột với keyword
class_ = "MyClass"
```

### Import

```python
# 1. Standard
import os
import sys

# 2. Third-party
import numpy as np
import requests

# 3. Local
from .utils import helper

# Mỗi import 1 dòng
import os
import sys

# Không
import os, sys

# Tránh wildcard
from module import *   # ❌
```

---

## 🎯 Pythonic Code

### EAFP > LBYL

```python
# ❌ LBYL
if "key" in d:
    val = d["key"]

# ✅ EAFP
try:
    val = d["key"]
except KeyError:
    val = None

# ✅ Better
val = d.get("key")
```

### Truthy/Falsy

```python
# ❌
if len(items) > 0:
if items != []:
if items is None:

# ✅
if items:
if not items:
if items is None:
```

### Enumerate

```python
# ❌
for i in range(len(items)):
    print(i, items[i])

# ✅
for i, item in enumerate(items):
    print(i, item)
```

### Zip

```python
# ❌
for i in range(len(names)):
    print(names[i], ages[i])

# ✅
for name, age in zip(names, ages):
    print(name, age)
```

### Multiple assignment

```python
# Hoán đổi
a, b = b, a

# Unpacking
first, *rest = [1, 2, 3, 4]

# Multiple return
def stats(ds):
    return min(ds), max(ds), sum(ds) / len(ds)

mn, mx, avg = stats([1, 2, 3])
```

### F-strings

```python
# ❌
"Hello, {}, you are {} years old".format(name, age)
"Hello, %s, you are %d years old" % (name, age)

# ✅
f"Hello, {name}, you are {age} years old"
```

### Comprehension

```python
# ❌
result = []
for x in nums:
    if x > 0:
        result.append(x ** 2)

# ✅
result = [x**2 for x in nums if x > 0]
```

---

## 🏗️ Tổ chức code

### Files nhỏ, focus

- 200-400 lines: tốt
- 400-800: chấp nhận
- 800+: refactor

### Tách concerns

```
my_app/
├── models/         # data structures
├── services/       # business logic
├── repositories/   # DB access
├── api/            # HTTP layer
├── utils/          # helpers
└── config.py
```

### Single Responsibility

```python
# ❌ Hàm làm nhiều việc
def process_user(data):
    user = parse(data)
    validate(user)
    save_to_db(user)
    send_email(user)
    return user

# ✅ Tách
def process_user(data):
    user = parse(data)
    validate(user)
    save_to_db(user)
    queue_welcome_email(user)
    return user
```

---

## 🔒 Type Hints

```python
# Cho mọi public API
def calculate_tax(amount: float, rate: float = 0.1) -> float:
    return amount * rate

# Cho dataclass / BaseModel
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str
    age: int = 0
```

→ Chi tiết: [[Type Hints]]

---

## 📦 Dependency Management

```bash
# Tạo venv mỗi dự án
python -m venv .venv

# Pin versions trong production
pip freeze > requirements.txt

# pyproject.toml hiện đại
```

```toml
[project]
dependencies = [
    "requests>=2.31",
    "fastapi~=0.110",
]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]
```

---

## 🛡️ Security

### Không hardcode secret

```python
# ❌
API_KEY = "sk-abc123..."

# ✅
import os
API_KEY = os.environ["API_KEY"]

# ✅ với pydantic-settings
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    api_key: str
    db_url: str

    class Config:
        env_file = ".env"

settings = Settings()
```

### Validate user input

```python
# ❌
query = f"SELECT * FROM users WHERE id = {user_id}"   # SQL injection!

# ✅
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

### .env không lên git

```gitignore
.env
.env.*
!.env.example
```

---

## 🧪 Testing

```python
# tests/test_calc.py
import pytest
from mymodule import add

def test_add_positive():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, -1) == -2

@pytest.mark.parametrize("a, b, expected", [
    (1, 1, 2),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

→ Chi tiết: [[Testing với pytest]]

---

## 🪵 Logging > print

```python
# ❌
print("User created")
print(f"Error: {e}")

# ✅
import logging
logger = logging.getLogger(__name__)

logger.info("User created: %s", user_id)
logger.exception("Failed to create user")
```

---

## ⚡ Performance

### Profile trước khi optimize

```python
import cProfile
cProfile.run("expensive_function()")

# Hoặc line_profiler cho chi tiết
```

### Built-in tốt hơn loop

```python
# ❌
total = 0
for x in nums:
    total += x

# ✅
total = sum(nums)
```

### Set/Dict cho lookup

```python
# ❌ O(n)
if x in big_list: ...

# ✅ O(1)
if x in big_set: ...
```

### Generator cho data lớn

```python
# ❌ Load hết RAM
sum([x**2 for x in range(10**9)])

# ✅ Lazy
sum(x**2 for x in range(10**9))
```

---

## 📝 Comments & Docstrings

```python
def calculate_haversine(p1, p2):
    """Tính khoảng cách 2 điểm trên trái đất (km).

    Dùng công thức Haversine với bán kính 6371 km.
    """
    # Workaround cho bug #1234 — sẽ xóa sau Q3 2026
    if p1 == p2:
        return 0
    ...
```

→ Chi tiết: [[Comment và Docstring]]

---

## 🛠️ Tools đề xuất

| Tool | Vai trò |
|---|---|
| **uv** ⭐ | Package manager (siêu nhanh) |
| **ruff** ⭐ | Linter + Formatter |
| **mypy** | Type checker |
| **pytest** | Testing |
| **pre-commit** | Hook trước commit |

### `pyproject.toml` mẫu

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B"]

[tool.mypy]
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

---

## ✅ Checklist trước commit

- [ ] Code chạy được
- [ ] Test pass
- [ ] Type check pass
- [ ] Linter sạch
- [ ] Đã xóa `print` debug
- [ ] Không hardcode secret
- [ ] Commit message rõ ràng

---

## 🔗 Liên kết

- [[Type Hints]]
- [[Testing với pytest]]
- [[Lộ trình học Python]]
- [PEP 8](https://peps.python.org/pep-0008/)
- [PEP 20 - Zen of Python](https://peps.python.org/pep-0020/)

#python #best-practices
