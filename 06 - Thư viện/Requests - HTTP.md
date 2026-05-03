---
tags:
  - python
  - library
  - http
created: 2026-05-03
---

# 🌐 Requests / httpx — HTTP Client

[[MOC - Học Python|← Trang chủ]]

> [!info] Lựa chọn?
> - **`requests`**: cổ điển, dễ dùng, sync only
> - **`httpx`**: hiện đại, hỗ trợ cả sync & async, HTTP/2 — **khuyên dùng**

---

## 📥 Cài đặt

```bash
pip install requests
# hoặc
pip install httpx
```

---

## 🎬 GET cơ bản

```python
import requests

r = requests.get("https://api.github.com")
print(r.status_code)         # 200
print(r.text)                # raw text
print(r.json())              # parse JSON
print(r.headers)
```

### Với httpx

```python
import httpx

r = httpx.get("https://api.github.com")
print(r.json())
```

---

## 🔧 Tham số

### Query parameters

```python
r = requests.get(
    "https://api.example.com/search",
    params={"q": "python", "page": 1, "limit": 20},
)
```

### Headers

```python
r = requests.get(
    "https://api.example.com",
    headers={
        "Authorization": "Bearer TOKEN",
        "User-Agent": "MyApp/1.0",
    },
)
```

### Timeout (LUÔN nên có)

```python
r = requests.get("https://example.com", timeout=10)
r = requests.get("https://example.com", timeout=(5, 30))   # (connect, read)
```

---

## 📤 POST / PUT / DELETE

```python
# JSON body
r = requests.post(
    "https://api.example.com/users",
    json={"name": "Nhân", "age": 25},
)

# Form data
r = requests.post(
    "https://api.example.com/login",
    data={"user": "nhan", "pass": "secret"},
)

# Upload file
with open("avatar.png", "rb") as f:
    r = requests.post(
        "https://api.example.com/upload",
        files={"file": f},
    )

# PUT / DELETE
requests.put(url, json={...})
requests.delete(url)
requests.patch(url, json={...})
```

---

## 🍪 Session (giữ cookie, header)

```python
session = requests.Session()
session.headers.update({"Authorization": "Bearer TOKEN"})

session.get("https://api.example.com/profile")
session.post("https://api.example.com/orders", json={...})

# Đóng khi xong
session.close()

# Hoặc dùng with
with requests.Session() as s:
    s.get(...)
```

> [!tip] Hiệu năng
> Session **tái sử dụng kết nối TCP** → nhanh hơn nhiều khi gọi API liên tiếp.

---

## ⚠️ Xử lý lỗi

```python
import requests
from requests.exceptions import HTTPError, Timeout, ConnectionError

try:
    r = requests.get("https://example.com", timeout=10)
    r.raise_for_status()                # raise nếu 4xx/5xx
    data = r.json()
except HTTPError as e:
    print(f"HTTP error: {e}")
except Timeout:
    print("Timeout")
except ConnectionError:
    print("Network error")
except requests.RequestException as e:
    print(f"Other error: {e}")
```

---

## 🔁 Retry với backoff

```python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

retry = Retry(
    total=3,
    backoff_factor=0.5,
    status_forcelist=[429, 500, 502, 503, 504],
)

session = requests.Session()
session.mount("https://", HTTPAdapter(max_retries=retry))

r = session.get("https://flaky-api.com")
```

---

## ⚡ Async với httpx

```python
import asyncio
import httpx

async def fetch(url):
    async with httpx.AsyncClient() as client:
        r = await client.get(url, timeout=10)
        return r.json()

async def main():
    urls = ["https://a.com", "https://b.com", "https://c.com"]
    results = await asyncio.gather(*[fetch(u) for u in urls])
    return results

asyncio.run(main())
```

→ Chi tiết: [[Async và Await]]

---

## 🔐 Auth

```python
# Basic Auth
requests.get(url, auth=("user", "pass"))

# Bearer Token
requests.get(url, headers={"Authorization": f"Bearer {token}"})

# OAuth2
from requests_oauthlib import OAuth2Session
```

---

## 📁 Stream — file lớn

```python
# Tải file lớn
with requests.get(url, stream=True, timeout=30) as r:
    r.raise_for_status()
    with open("file.zip", "wb") as f:
        for chunk in r.iter_content(chunk_size=8192):
            f.write(chunk)
```

---

## 🍪 Cookie

```python
r = requests.get(url, cookies={"session_id": "abc123"})
print(r.cookies)

# Trong session, cookie tự lưu
session = requests.Session()
session.get(login_url, data={...})   # set cookie
session.get(protected_url)           # gửi cookie
```

---

## 🔍 Debug

```python
import logging
import http.client

http.client.HTTPConnection.debuglevel = 1
logging.basicConfig(level=logging.DEBUG)
```

---

## 🌐 Web Scraping

Kết hợp với `BeautifulSoup`:

```bash
pip install requests beautifulsoup4
```

```python
import requests
from bs4 import BeautifulSoup

r = requests.get("https://example.com")
soup = BeautifulSoup(r.text, "html.parser")

for link in soup.find_all("a"):
    print(link.get("href"))

title = soup.find("h1").text
items = soup.select(".product .name")
```

---

## ✅ Best Practices

1. **Luôn set timeout** — tránh treo vô hạn
2. **Dùng Session** khi gọi nhiều request
3. **Xử lý lỗi** với try/except
4. **Retry với backoff** cho API không ổn định
5. **Pagination** cho API trả nhiều data
6. **Rate limit** — tôn trọng API quota
7. **Cache** với `requests-cache` cho data ít đổi

---

## 💪 Bài tập

1. Lấy thông tin GitHub user, in repos.
2. Web scraper lấy giá sản phẩm.
3. Download tất cả ảnh từ URL.
4. CLI tool kiểm tra API status.
5. Async crawler 100 URL cùng lúc.

---

## 🔗 Liên kết

- [[Async và Await]]
- [[FastAPI]]
- [[Standard Library]]

#python #http
