---
tags:
  - python
  - advanced
  - async
created: 2026-05-03
---

# ⚡ Async và Await

[[MOC - Học Python|← Trang chủ]]

> [!info] Async là gì?
> Cơ chế **concurrency** trong Python — chạy nhiều task song song trên 1 thread, hiệu quả với I/O-bound (network, disk).

---

## 🆚 So sánh Concurrency

| | Threading | Multiprocessing | Asyncio |
|---|---|---|---|
| Đơn vị | Thread | Process | Coroutine |
| Bị GIL? | Có | Không | Có (1 thread) |
| Chia sẻ memory | Có | Khó | Có |
| Phù hợp | I/O-bound | CPU-bound | I/O-bound, nhiều task |
| Overhead | Trung bình | Cao | Thấp |

---

## 🎬 Cơ bản

```python
import asyncio

async def hello():           # định nghĩa coroutine
    print("Bắt đầu")
    await asyncio.sleep(1)   # nhường CPU
    print("Kết thúc")

asyncio.run(hello())
```

> [!warning] Coroutine khác hàm thường
> ```python
> hello()               # ❌ trả về coroutine, KHÔNG chạy
> asyncio.run(hello())  # ✅ chạy thực sự
> ```

---

## 🚀 Chạy song song

### `asyncio.gather`

```python
import asyncio

async def fetch(url):
    print(f"Fetch {url}")
    await asyncio.sleep(1)
    return f"data of {url}"

async def main():
    results = await asyncio.gather(
        fetch("a.com"),
        fetch("b.com"),
        fetch("c.com"),
    )
    print(results)

asyncio.run(main())
# Tất cả chạy song song → mất ~1s thay vì 3s
```

### `asyncio.create_task`

Tạo task chạy nền.

```python
async def main():
    task1 = asyncio.create_task(fetch("a.com"))
    task2 = asyncio.create_task(fetch("b.com"))

    # Làm việc khác trong khi chờ
    print("Đang chờ...")

    result1 = await task1
    result2 = await task2
```

### `asyncio.TaskGroup` (Python 3.11+) — khuyên dùng

```python
async def main():
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("a.com"))
        t2 = tg.create_task(fetch("b.com"))
    # Tự đợi tất cả & xử lý exception sạch sẽ
    print(t1.result(), t2.result())
```

---

## ⏰ Timeout

```python
async def main():
    try:
        result = await asyncio.wait_for(slow_fn(), timeout=2.0)
    except asyncio.TimeoutError:
        print("Quá lâu!")

# Python 3.11+
async def main():
    async with asyncio.timeout(2.0):
        await slow_fn()
```

---

## 🌊 Async iterator & generator

```python
async def async_range(n):
    for i in range(n):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async for x in async_range(5):
        print(x)
```

### Async comprehension

```python
result = [x async for x in async_range(5)]
```

---

## 🧰 Async context manager

```python
class AsyncFile:
    def __init__(self, path):
        self.path = path

    async def __aenter__(self):
        self.f = await asyncio.to_thread(open, self.path)
        return self.f

    async def __aexit__(self, *args):
        await asyncio.to_thread(self.f.close)

async with AsyncFile("data.txt") as f:
    ...
```

---

## 🌐 HTTP async — `httpx` / `aiohttp`

```python
import httpx
import asyncio

async def fetch_one(client, url):
    r = await client.get(url)
    return r.text

async def main():
    async with httpx.AsyncClient() as client:
        urls = ["https://a.com", "https://b.com", "https://c.com"]
        results = await asyncio.gather(*[fetch_one(client, u) for u in urls])
        print([len(r) for r in results])

asyncio.run(main())
```

---

## 🔄 Bridge sync ↔ async

### Chạy hàm sync trong async

```python
result = await asyncio.to_thread(blocking_function, arg1, arg2)
```

### Chạy async trong sync

```python
result = asyncio.run(async_func())
```

---

## ⚠️ Bẫy thường gặp

### 1. Quên await

```python
async def fetch(url): ...

# ❌ Không chạy thực
result = fetch("a.com")        # coroutine object

# ✅
result = await fetch("a.com")
```

### 2. Dùng sleep blocking trong async

```python
import time

async def bad():
    time.sleep(1)              # ❌ block event loop

async def good():
    await asyncio.sleep(1)     # ✅
```

### 3. Mix sync I/O trong async

```python
async def bad():
    data = open("file.txt").read()   # ❌ blocking

async def good():
    data = await asyncio.to_thread(lambda: open("file.txt").read())
    # Hoặc dùng aiofiles
```

---

## 🎯 Khi nào dùng async?

✅ **Phù hợp:**
- Nhiều API call
- Web scraping nhiều URL
- WebSocket, chat, real-time
- Web server (FastAPI, aiohttp)

❌ **Không phù hợp:**
- CPU-bound (xử lý số liệu, ML) → dùng `multiprocessing`
- Code đơn giản 1 task → sync vẫn ổn

---

## 💪 Bài tập

1. Tải song song 10 URL với `httpx`.
2. Đọc nhiều file song song.
3. Chat client async với input/output không block.
4. Web scraper async với rate limit.

---

## 🔗 Liên kết

- [[Generator]]
- [[Context Manager]]
- [[FastAPI]]
- [[Requests - HTTP]]

#python #async
