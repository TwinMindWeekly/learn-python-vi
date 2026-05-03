---
tags:
  - python
  - library
  - stdlib
created: 2026-05-03
---

# 📚 Standard Library

[[MOC - Học Python|← Trang chủ]]

> [!info] "Batteries included"
> Python đi kèm rất nhiều module hữu ích — không cần cài đặt thêm.

---

## 📅 datetime — Ngày giờ

```python
from datetime import datetime, date, time, timedelta, timezone

# Hiện tại
now = datetime.now()
today = date.today()

# Tạo
dt = datetime(2026, 5, 3, 10, 30)
d = date(2026, 5, 3)

# Format
now.strftime("%Y-%m-%d %H:%M:%S")    # '2026-05-03 10:30:00'
now.isoformat()                       # '2026-05-03T10:30:00'

# Parse
dt = datetime.strptime("2026-05-03", "%Y-%m-%d")
dt = datetime.fromisoformat("2026-05-03T10:30:00")

# Tính toán
tomorrow = today + timedelta(days=1)
diff = datetime(2026, 12, 31) - now
diff.days                              # số ngày

# Timezone
utc_now = datetime.now(timezone.utc)
```

> [!tip] Hiện đại hơn
> Dùng [pendulum](https://pendulum.eustace.io/) hoặc [arrow](https://arrow.readthedocs.io/) cho timezone-aware tốt hơn.

---

## 🛣️ pathlib — Đường dẫn

```python
from pathlib import Path

p = Path("data/users.txt")

p.exists()
p.is_file()
p.is_dir()
p.parent
p.name
p.stem
p.suffix
p.absolute()

# Đọc/ghi nhanh
p.read_text(encoding="utf-8")
p.write_text("Hello", encoding="utf-8")

# Glob
list(Path(".").glob("*.py"))
list(Path(".").rglob("*.py"))      # đệ quy

# Tạo
Path("logs").mkdir(parents=True, exist_ok=True)
```

→ Chi tiết: [[Làm việc với File]]

---

## 🎲 random — Ngẫu nhiên

```python
import random

random.random()                # [0, 1)
random.uniform(1, 10)          # float
random.randint(1, 10)          # int (cả 2 đầu)
random.choice([1, 2, 3])
random.choices([1, 2, 3], k=5)             # với lặp
random.sample([1, 2, 3, 4], k=2)           # không lặp
random.shuffle([1, 2, 3])                  # in-place

# Seed (reproducible)
random.seed(42)
```

> [!warning] Bảo mật
> `random` KHÔNG dùng cho mật khẩu/token. Dùng `secrets`:
> ```python
> import secrets
> secrets.token_urlsafe(32)
> secrets.choice([...])
> ```

---

## 📦 collections

```python
from collections import (
    Counter, defaultdict, OrderedDict,
    namedtuple, deque, ChainMap
)

# Counter
Counter("abracadabra").most_common(2)   # [('a', 5), ('b', 2)]

# defaultdict
groups = defaultdict(list)
groups["dev"].append("Nhân")            # tự tạo list

# deque (queue 2 đầu, O(1))
q = deque([1, 2, 3])
q.append(4)
q.appendleft(0)
q.popleft()

# namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)

# ChainMap (gộp dict)
defaults = {"theme": "light", "lang": "en"}
user = {"theme": "dark"}
config = ChainMap(user, defaults)
config["theme"]    # 'dark' (user override)
```

---

## 🔁 itertools

```python
from itertools import (
    count, cycle, repeat,
    chain, islice, tee,
    combinations, permutations, product,
    groupby, accumulate, takewhile, dropwhile, pairwise
)

list(islice(count(0, 2), 5))                 # [0, 2, 4, 6, 8]
list(combinations([1,2,3], 2))               # [(1,2),(1,3),(2,3)]
list(permutations([1,2,3], 2))               # [(1,2),(1,3),(2,1),...]
list(product([1,2], "ab"))                   # [(1,'a'),(1,'b'),(2,'a'),(2,'b')]
list(accumulate([1,2,3,4]))                  # [1, 3, 6, 10]
list(pairwise([1,2,3,4]))                    # [(1,2),(2,3),(3,4)]
```

---

## 🔧 functools

```python
from functools import (
    reduce, partial, lru_cache, cache,
    wraps, singledispatch, total_ordering
)

# reduce
reduce(lambda a, b: a + b, [1, 2, 3, 4])   # 10

# partial — fix một số tham số
def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
square(5)    # 25

# Cache
@cache
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

---

## 📊 json

```python
import json

# String
data = {"name": "Nhân", "age": 25}
s = json.dumps(data, ensure_ascii=False, indent=2)
d = json.loads(s)

# File
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("data.json", encoding="utf-8") as f:
    data = json.load(f)
```

---

## 📋 csv

```python
import csv

with open("data.csv", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"])

with open("out.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "Nhân", "age": 25})
```

---

## 🌐 urllib & urllib.request

```python
from urllib.request import urlopen
from urllib.parse import urlencode, quote

# GET
with urlopen("https://api.github.com") as r:
    data = r.read()

# Encode params
params = urlencode({"q": "python", "page": 1})
url = f"https://example.com?{params}"
```

> [!tip] Dùng `requests` hoặc `httpx`
> Đẹp và dễ hơn `urllib`.

---

## 📝 logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
)

logger = logging.getLogger(__name__)

logger.debug("Chi tiết debug")
logger.info("Thông tin")
logger.warning("Cảnh báo")
logger.error("Lỗi")
logger.exception("Lỗi + traceback")
```

---

## 🧮 math

```python
import math

math.pi
math.e
math.sqrt(16)         # 4.0
math.pow(2, 10)       # 1024.0
math.log(100, 10)     # 2.0
math.factorial(5)     # 120
math.gcd(12, 18)      # 6
math.ceil(4.2)        # 5
math.floor(4.8)       # 4
math.inf
math.nan
math.isnan(float("nan"))
```

---

## 💻 os & sys

```python
import os, sys

# OS
os.getcwd()
os.environ.get("HOME")
os.environ["MY_VAR"] = "value"
os.cpu_count()

# Sys
sys.argv          # tham số CLI
sys.exit(0)
sys.path
sys.platform      # 'win32', 'linux', 'darwin'
sys.version
```

---

## 🧰 subprocess — chạy shell

```python
import subprocess

result = subprocess.run(
    ["git", "status"],
    capture_output=True,
    text=True,
    check=True,
)
print(result.stdout)
```

---

## 🌟 Khác

| Module | Mục đích |
|---|---|
| `re` | Regex → [[Regular Expression]] |
| `enum` | Enumeration |
| `typing` | Type hints → [[Type Hints]] |
| `dataclasses` | Data class → [[Dataclass]] |
| `asyncio` | Async → [[Async và Await]] |
| `unittest` | Testing |
| `argparse` | CLI argument |
| `configparser` | INI files |
| `sqlite3` | SQLite DB |
| `socket` | Network low-level |
| `threading` | Multi-thread |
| `multiprocessing` | Multi-process |
| `concurrent.futures` | Thread/Process pool |
| `hashlib` | Hash MD5/SHA |
| `base64` | Encode/decode |
| `gzip`, `zipfile`, `tarfile` | Nén |

---

## 🔗 Liên kết

- [[Module và Package]]
- [[Làm việc với File]]
- [[Type Hints]]

#python #stdlib
