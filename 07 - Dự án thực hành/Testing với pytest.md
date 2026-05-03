---
tags:
  - python
  - testing
  - pytest
created: 2026-05-03
---

# 🧪 Testing với pytest

[[MOC - Học Python|← Trang chủ]]

> [!info] pytest
> Framework test phổ biến nhất của Python — đơn giản, mạnh mẽ, nhiều plugin.

---

## 📥 Cài đặt

```bash
pip install pytest pytest-cov
```

---

## 🎬 Test cơ bản

### `mymath.py`

```python
def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError("b ≠ 0")
    return a / b
```

### `test_mymath.py`

```python
import pytest
from mymath import add, divide

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    assert add(0, 0) == 0

def test_divide():
    assert divide(10, 2) == 5

def test_divide_by_zero():
    with pytest.raises(ValueError):
        divide(10, 0)
```

### Chạy

```bash
pytest                  # tất cả
pytest test_file.py     # 1 file
pytest -v               # verbose
pytest -k "add"         # chỉ test có "add" trong tên
pytest --tb=short       # traceback ngắn
```

---

## 📂 Cấu trúc dự án

```
my_project/
├── src/
│   └── mymodule/
│       ├── __init__.py
│       └── calc.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py        # fixture chung
│   └── test_calc.py
└── pyproject.toml
```

### `pyproject.toml`

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = "-v --tb=short"
```

---

## 🎁 Fixtures — setup/teardown

```python
import pytest

@pytest.fixture
def sample_user():
    return {"name": "Nhân", "age": 25}

def test_user_name(sample_user):
    assert sample_user["name"] == "Nhân"

def test_user_age(sample_user):
    assert sample_user["age"] == 25
```

### Fixture với cleanup

```python
@pytest.fixture
def db():
    conn = create_db()
    yield conn         # test chạy ở đây
    conn.close()       # cleanup

def test_query(db):
    result = db.query("SELECT 1")
    assert result == 1
```

### Fixture scope

```python
@pytest.fixture(scope="function")  # mặc định, mỗi test 1 lần
@pytest.fixture(scope="class")     # mỗi class 1 lần
@pytest.fixture(scope="module")    # mỗi file 1 lần
@pytest.fixture(scope="session")   # cho cả test session
def expensive_resource(): ...
```

### conftest.py — fixture dùng chung

```python
# conftest.py
import pytest

@pytest.fixture
def app():
    from myapp import create_app
    return create_app(testing=True)
```

→ Tất cả test trong thư mục đều dùng được.

---

## 🔁 Parametrize — chạy nhiều case

```python
import pytest

@pytest.mark.parametrize("a, b, expected", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0),
    (100, 200, 300),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

Output:
```
test_add[2-3-5] PASSED
test_add[0-0-0] PASSED
test_add[-1-1-0] PASSED
test_add[100-200-300] PASSED
```

### Parametrize với id

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", 5),
    ("", 0),
    ("a b c", 5),
], ids=["normal", "empty", "with_spaces"])
def test_len(input, expected):
    assert len(input) == expected
```

---

## ⚠️ Test exception

```python
def test_divide_by_zero():
    with pytest.raises(ValueError) as exc_info:
        divide(10, 0)
    assert "≠ 0" in str(exc_info.value)

# Match pattern
def test_error_message():
    with pytest.raises(ValueError, match=r"b ≠ 0"):
        divide(10, 0)
```

---

## 🔍 Assertion

pytest có "assert rewriting" — message lỗi rất rõ.

```python
def test_compare():
    a = [1, 2, 3]
    b = [1, 2, 4]
    assert a == b

# Output:
# assert [1, 2, 3] == [1, 2, 4]
#   At index 2 diff: 3 != 4
```

### Assert đặc biệt

```python
import pytest

# Float
assert pytest.approx(0.1 + 0.2) == 0.3

# Sắp xỉ với tolerance
assert pytest.approx(value, rel=1e-3) == expected

# Mọi/bất kỳ
assert all(x > 0 for x in nums)
assert any(x > 10 for x in nums)
```

---

## 🏷️ Markers

```python
@pytest.mark.slow
def test_heavy():
    ...

@pytest.mark.skip(reason="Tính năng chưa làm")
def test_future():
    ...

@pytest.mark.skipif(sys.platform == "win32", reason="Linux only")
def test_unix():
    ...

@pytest.mark.xfail(reason="Bug đã biết")
def test_known_bug():
    ...
```

### Chạy theo marker

```bash
pytest -m slow
pytest -m "not slow"
```

---

## 🎭 Mock

```python
from unittest.mock import Mock, patch

# Mock object
mock_db = Mock()
mock_db.query.return_value = [{"id": 1}]

# Patch (thay thế tạm thời)
@patch("mymodule.requests.get")
def test_fetch(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.json.return_value = {"data": "ok"}

    result = fetch_data("http://example.com")
    assert result == {"data": "ok"}
    mock_get.assert_called_once_with("http://example.com")

# Context manager
def test_with():
    with patch("mymodule.send_email") as mock_send:
        process_user(user)
        mock_send.assert_called_once()
```

### pytest-mock (đẹp hơn)

```bash
pip install pytest-mock
```

```python
def test_fetch(mocker):
    mock_get = mocker.patch("mymodule.requests.get")
    mock_get.return_value.json.return_value = {"data": "ok"}

    result = fetch_data("http://example.com")
    assert result == {"data": "ok"}
```

---

## 📊 Coverage

```bash
pytest --cov=src tests/
pytest --cov=src --cov-report=html

# Mở htmlcov/index.html
```

### Cấu hình

```toml
[tool.coverage.run]
source = ["src"]
omit = ["*/tests/*", "*/migrations/*"]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
]
```

> [!tip] Mục tiêu
> 80%+ coverage cho code mới. Test phần logic core kỹ hơn boilerplate.

---

## 🎯 Best Practices

### 1. AAA pattern

```python
def test_user_creation():
    # Arrange
    data = {"name": "Nhân", "age": 25}

    # Act
    user = User.create(data)

    # Assert
    assert user.name == "Nhân"
    assert user.id is not None
```

### 2. Tên test rõ ràng

```python
# ❌
def test_1(): ...

# ✅
def test_user_creation_with_valid_data():
def test_login_fails_with_wrong_password():
```

### 3. 1 assert / test (lý tưởng)

```python
# ❌ Test nhiều thứ
def test_user():
    user = create_user(...)
    assert user.name == "Nhân"
    assert user.age == 25
    assert user.is_active

# ✅ Tách
def test_user_name(): ...
def test_user_age(): ...
def test_user_default_active(): ...
```

### 4. Test isolation

Mỗi test độc lập, không phụ thuộc thứ tự.

### 5. Fast tests

Test unit nhanh, mock external dependency. Integration test có thể chậm hơn.

---

## 🚀 Plugins hữu ích

| Plugin | Mục đích |
|---|---|
| `pytest-cov` | Coverage |
| `pytest-mock` | Mock helper |
| `pytest-xdist` | Chạy parallel |
| `pytest-asyncio` | Test async code |
| `pytest-django` | Test Django |
| `pytest-benchmark` | Benchmark |
| `hypothesis` | Property-based testing |

---

## 💪 Bài tập

1. Test toàn bộ class `BankAccount`.
2. Mock API call trong web scraper.
3. Parametrize test cho validate email.
4. Test pytest fixture cho DB tạm.

---

## 🔗 Liên kết

- [[Best Practices]]
- [[Xử lý lỗi - Exception]]
- [[Decorator]]

#python #testing
