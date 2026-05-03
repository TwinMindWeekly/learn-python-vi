---
tags:
  - python
  - setup
  - bắt-đầu
created: 2026-05-03
---

# ⚙️ Cài đặt Python

[[MOC - Học Python|← Trang chủ]] | [[Lộ trình học Python|Lộ trình]]

---

## 🪟 Windows

### Cách 1: Tải từ trang chính thức (khuyến nghị)

1. Truy cập [python.org/downloads](https://python.org/downloads)
2. Tải phiên bản mới nhất (hiện tại: Python 3.13+)
3. **Quan trọng:** Tick vào **"Add Python to PATH"** khi cài
4. Chọn "Install Now"

### Cách 2: Microsoft Store

```powershell
# Mở PowerShell và gõ
python
# Sẽ tự mở Microsoft Store để cài đặt
```

### Cách 3: Winget

```powershell
winget install Python.Python.3.13
```

---

## 🍎 macOS

```bash
# Dùng Homebrew (khuyến nghị)
brew install python@3.13

# Hoặc tải installer từ python.org
```

---

## 🐧 Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

---

## ✅ Kiểm tra cài đặt

```bash
python --version
# hoặc
python3 --version

pip --version
```

> [!tip] Kết quả mong đợi
> ```
> Python 3.13.x
> pip 24.x.x
> ```

---

## 📦 Quản lý nhiều phiên bản Python

### Windows: pyenv-win

```powershell
# Cài qua pip
pip install pyenv-win --target $HOME\.pyenv

# Sử dụng
pyenv install 3.12.0
pyenv install 3.13.0
pyenv global 3.13.0
```

### macOS/Linux: pyenv

```bash
curl https://pyenv.run | bash
pyenv install 3.13.0
pyenv global 3.13.0
```

---

## 🌟 Công cụ hiện đại: uv (khuyên dùng 2026)

`uv` là package manager siêu nhanh thay thế pip + venv + pyenv.

```bash
# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Sử dụng
uv python install 3.13
uv venv
uv pip install requests
```

> [!success] Tại sao chọn uv?
> - Nhanh hơn pip 10-100x
> - Tự quản lý phiên bản Python
> - Tích hợp venv, pip, pip-tools

---

## 🔗 Tiếp theo

- [[Môi trường ảo - venv]]
- [[Công cụ phát triển]]
- [[Biến và Kiểu dữ liệu]]

#python #setup
