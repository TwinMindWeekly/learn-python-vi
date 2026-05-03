---
tags:
  - python
  - setup
  - venv
created: 2026-05-03
---

# 📦 Môi trường ảo - venv

[[MOC - Học Python|← Trang chủ]]

> [!info] Vì sao cần venv?
> Mỗi dự án Python cần các thư viện và phiên bản khác nhau. **Môi trường ảo** giúp cô lập dependencies, tránh xung đột giữa các dự án.

---

## 🎯 Tạo môi trường ảo

```bash
# Tạo venv tên là .venv (ẩn)
python -m venv .venv
```

### Kích hoạt

| Hệ điều hành | Lệnh |
|---|---|
| Windows (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Windows (CMD) | `.venv\Scripts\activate.bat` |
| macOS/Linux | `source .venv/bin/activate` |

### Thoát môi trường

```bash
deactivate
```

---

## 📥 Cài đặt thư viện

```bash
# Sau khi activate venv
pip install requests pandas

# Lưu danh sách
pip freeze > requirements.txt

# Cài lại từ file
pip install -r requirements.txt
```

---

## ⚡ Dùng uv (hiện đại hơn)

```bash
# Tạo venv tự động + cài Python
uv venv

# Cài package vào venv
uv pip install requests

# Chạy script không cần activate
uv run python main.py
```

---

## 📋 .gitignore mẫu

```gitignore
# Virtual environment
.venv/
venv/
env/

# Python cache
__pycache__/
*.pyc
*.pyo

# IDE
.vscode/
.idea/

# Distribution
dist/
build/
*.egg-info/
```

---

## 🏗️ Cấu trúc dự án chuẩn

```
my_project/
├── .venv/              # Môi trường ảo (không commit)
├── src/
│   └── my_project/
│       ├── __init__.py
│       └── main.py
├── tests/
│   └── test_main.py
├── .gitignore
├── pyproject.toml      # Cấu hình dự án
├── README.md
└── requirements.txt
```

---

## 🔗 Liên kết

- [[Cài đặt Python]]
- [[Module và Package]]
- [[Best Practices]]

#python #setup #venv
