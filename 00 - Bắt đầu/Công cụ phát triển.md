---
tags:
  - python
  - tools
  - bắt-đầu
created: 2026-05-03
---

# 🛠️ Công cụ phát triển Python

[[MOC - Học Python|← Trang chủ]]

---

## 💻 IDE / Editor

### VS Code (khuyên dùng cho người mới)

**Extensions cần cài:**
- `Python` (Microsoft) — chính thức
- `Pylance` — type checking, autocomplete
- `Ruff` — linter/formatter siêu nhanh
- `Jupyter` — chạy notebook

```json
// .vscode/settings.json
{
  "python.defaultInterpreterPath": ".venv/Scripts/python.exe",
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true
  }
}
```

### PyCharm

- **Community** (miễn phí) đủ dùng cho mọi người
- **Professional** có thêm Django, database tools

### Cursor / Claude Code

IDE tích hợp AI, tăng tốc code 2-3x.

---

## 🧹 Linter & Formatter

| Tool | Vai trò | Lệnh |
|---|---|---|
| **Ruff** | Linter + Formatter (mới, siêu nhanh) | `ruff check .` / `ruff format .` |
| **Black** | Formatter cổ điển | `black .` |
| **mypy** | Type checker | `mypy src/` |
| **pylint** | Linter chi tiết | `pylint src/` |

### Cài tất cả với uv

```bash
uv pip install ruff mypy
```

### `pyproject.toml` mẫu

```toml
[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP"]

[tool.mypy]
python_version = "3.13"
strict = true
```

---

## 🧪 Testing

- **pytest** — framework test phổ biến nhất → [[Testing với pytest]]
- **coverage.py** — đo độ phủ test
- **hypothesis** — property-based testing

```bash
uv pip install pytest pytest-cov
pytest --cov=src tests/
```

---

## 📦 Package Manager

| Tool | Mô tả |
|---|---|
| **pip** | Mặc định, chậm |
| **uv** ⭐ | Nhanh nhất, all-in-one |
| **poetry** | Quản lý dependency + publish |
| **pipx** | Cài CLI tool global |

---

## 🐳 Docker (production)

```dockerfile
FROM python:3.13-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
CMD ["python", "main.py"]
```

---

## 📓 Jupyter Notebook

Phù hợp cho data science, học tập tương tác.

```bash
uv pip install jupyter
jupyter notebook
```

Hoặc dùng VS Code mở file `.ipynb` trực tiếp.

---

## 🔗 Liên kết

- [[Cài đặt Python]]
- [[Môi trường ảo - venv]]
- [[Best Practices]]
- [[Testing với pytest]]

#python #tools
