---
tags:
  - python
  - module
  - package
created: 2026-05-03
---

# 📦 Module và Package

[[MOC - Học Python|← Trang chủ]]

> [!info] Khái niệm
> - **Module**: 1 file `.py`
> - **Package**: thư mục chứa nhiều module (có `__init__.py`)
> - **Library**: bộ nhiều package
> - **Framework**: thư viện lớn, định hình kiến trúc dự án

---

## 📥 Import

### Các cách import

```python
# Import toàn bộ module
import math
math.sqrt(16)        # 4.0

# Đặt alias
import numpy as np
np.array([1, 2, 3])

# Import 1 phần
from math import sqrt, pi
sqrt(16)

# Import tất cả (KHÔNG khuyến nghị)
from math import *

# Import với alias
from math import sqrt as square_root
```

### Thứ tự import (PEP 8)

```python
# 1. Standard library
import os
import sys
from datetime import datetime

# 2. Third-party
import requests
import numpy as np

# 3. Local
from .utils import helper
from myapp.models import User
```

---

## 🛠️ Tạo module

### `mymath.py`

```python
"""Module toán học của tôi."""

PI = 3.14159

def square(x):
    """Tính bình phương."""
    return x ** 2

def cube(x):
    return x ** 3

if __name__ == "__main__":
    # Chỉ chạy khi file này được gọi trực tiếp
    print(square(5))
```

### Sử dụng

```python
import mymath

mymath.PI
mymath.square(4)

from mymath import square
square(4)
```

---

## 🎯 `if __name__ == "__main__"`

Khi 1 file Python được:
- **Chạy trực tiếp**: `__name__ == "__main__"`
- **Import từ file khác**: `__name__ == "tên_module"`

```python
# tools.py
def add(a, b):
    return a + b

def main():
    print(add(2, 3))

if __name__ == "__main__":
    main()
```

→ Khi `python tools.py` thì chạy `main()`. Khi `import tools` thì không.

---

## 📁 Package

### Cấu trúc

```
my_package/
├── __init__.py        # Bắt buộc (có thể rỗng)
├── module_a.py
├── module_b.py
└── subpackage/
    ├── __init__.py
    └── module_c.py
```

### `__init__.py`

Thực thi khi package được import.

```python
# my_package/__init__.py
"""My package - description."""

__version__ = "1.0.0"

from .module_a import some_function
from .module_b import AnotherClass

__all__ = ["some_function", "AnotherClass"]
```

### Sử dụng

```python
import my_package
my_package.some_function()

from my_package import some_function
from my_package.subpackage import module_c
from my_package.subpackage.module_c import helper
```

---

## 🎯 Relative vs Absolute import

```python
# my_package/module_b.py

# Absolute (khuyến nghị)
from my_package.module_a import func_a
from my_package.subpackage.module_c import func_c

# Relative
from .module_a import func_a            # cùng package
from .subpackage import module_c         # subpackage
from ..other_package import something    # package cha
```

---

## 🌟 Module quan trọng trong stdlib

| Module | Mục đích |
|---|---|
| `os` | Tương tác hệ điều hành |
| `sys` | Hệ thống Python |
| `pathlib` | Xử lý đường dẫn (modern) |
| `json` | JSON |
| `csv` | CSV |
| `datetime` | Ngày giờ |
| `math` | Toán học |
| `random` | Số ngẫu nhiên |
| `re` | Regular expression |
| `collections` | Cấu trúc dữ liệu |
| `itertools` | Iterator tools |
| `functools` | Function tools |
| `typing` | Type hints |
| `subprocess` | Chạy shell command |
| `urllib` | URL/HTTP |
| `logging` | Logging |

→ Chi tiết: [[Standard Library]]

---

## 📥 Cài thư viện ngoài

```bash
# Pip
pip install requests pandas

# Pip + venv
python -m venv .venv
source .venv/bin/activate     # macOS/Linux
.venv\Scripts\activate        # Windows
pip install requests

# uv (siêu nhanh, khuyên dùng)
uv add requests
```

### requirements.txt

```
requests>=2.31.0
pandas==2.1.0
numpy~=1.26.0
```

```bash
pip install -r requirements.txt
pip freeze > requirements.txt
```

---

## 🏗️ Cấu trúc dự án chuẩn

```
my_project/
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── main.py
│       ├── models.py
│       └── utils.py
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── docs/
├── .gitignore
├── pyproject.toml
├── README.md
└── requirements.txt
```

### `pyproject.toml` mẫu

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "My awesome Python project"
authors = [{name = "Nhân", email = "nhan@example.com"}]
requires-python = ">=3.10"
dependencies = [
    "requests>=2.31",
    "pandas>=2.0",
]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

---

## 💪 Bài tập

1. Tạo module `calculator.py` với 4 phép toán cơ bản, viết test.
2. Tạo package `string_utils` với các module tách biệt.
3. Đọc file `requirements.txt` và in ra phiên bản các thư viện.

---

## 🔗 Liên kết

- [[Hàm - Function]]
- [[Môi trường ảo - venv]]
- [[Standard Library]]
- [[Best Practices]]

#python #module #package
