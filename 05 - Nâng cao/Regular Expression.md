---
tags:
  - python
  - advanced
  - regex
created: 2026-05-03
---

# 🔍 Regular Expression

[[MOC - Học Python|← Trang chủ]]

> [!info] Regex là gì?
> Mẫu chuỗi để **tìm kiếm**, **thay thế**, **validate**. Module: `re`.

---

## 🎬 Cơ bản

```python
import re

text = "Email: nhan@example.com, phone: 0901234567"

# Tìm
m = re.search(r"\d+", text)
if m:
    print(m.group())   # 0901234567

# Tìm tất cả
re.findall(r"\d+", text)   # ['0901234567']

# Thay thế
re.sub(r"\d", "*", text)
# 'Email: nhan@example.com, phone: **********'

# Tách
re.split(r"\s*,\s*", text)
# ['Email: nhan@example.com', 'phone: 0901234567']
```

---

## 🧱 Ký tự đặc biệt

| Pattern | Khớp |
|---|---|
| `.` | 1 ký tự bất kỳ (trừ newline) |
| `\d` | 1 chữ số |
| `\D` | 1 ký tự không phải chữ số |
| `\w` | 1 ký tự word `[a-zA-Z0-9_]` |
| `\W` | không phải word |
| `\s` | 1 khoảng trắng |
| `\S` | không phải khoảng trắng |
| `\b` | ranh giới word |
| `^` | đầu chuỗi |
| `$` | cuối chuỗi |

---

## 🔢 Lượng từ (quantifier)

| Pattern | Khớp |
|---|---|
| `*` | 0 hoặc nhiều |
| `+` | 1 hoặc nhiều |
| `?` | 0 hoặc 1 |
| `{n}` | đúng n lần |
| `{n,}` | n lần trở lên |
| `{n,m}` | n đến m lần |

```python
re.findall(r"\d{3}", "abc123 4567 89")     # ['123', '456']
re.findall(r"\d{2,4}", "1 22 333 4444 55555") # ['22', '333', '4444', '5555']
```

---

## 🎯 Ký tự lớp

```python
[abc]       # a, b, hoặc c
[a-z]       # a đến z
[A-Z]       # A đến Z
[0-9]       # số
[^abc]      # không phải a, b, c
[a-zA-Z]    # cả hoa và thường

re.findall(r"[aeiou]", "hello")    # ['e', 'o']
re.findall(r"[^aeiou ]", "hello")  # ['h', 'l', 'l']
```

---

## 🎁 Group

```python
text = "Nhân: 25"

m = re.search(r"(\w+): (\d+)", text)
m.group()       # 'Nhân: 25'
m.group(0)      # 'Nhân: 25'
m.group(1)      # 'Nhân'
m.group(2)      # '25'
m.groups()      # ('Nhân', '25')

# Named group
m = re.search(r"(?P<name>\w+): (?P<age>\d+)", text)
m.group("name")  # 'Nhân'
m.groupdict()    # {'name': 'Nhân', 'age': '25'}
```

### Non-capturing group

```python
re.findall(r"(?:abc)+", "abcabcabc")    # ['abcabcabc'] — không capture
```

---

## 🎯 Lookahead / Lookbehind

```python
# Lookahead — phía sau là gì
re.findall(r"\d+(?=USD)", "100USD 200EUR")   # ['100']

# Negative lookahead — phía sau KHÔNG phải gì
re.findall(r"\d+(?!USD)", "100USD 200EUR")   # ['00', '200']

# Lookbehind — phía trước là gì
re.findall(r"(?<=\$)\d+", "$100 €200")       # ['100']

# Negative lookbehind
re.findall(r"(?<!\$)\d+", "$100 €200")       # ['00', '200']
```

---

## ⚡ Compile (tăng tốc)

Khi dùng pattern nhiều lần:

```python
pattern = re.compile(r"\d+")

pattern.findall("abc 123 def 456")
pattern.search("hello 42")
```

---

## 🏷️ Flags

```python
re.IGNORECASE   # re.I — không phân biệt hoa thường
re.MULTILINE    # re.M — ^ và $ khớp đầu/cuối mỗi dòng
re.DOTALL       # re.S — . khớp cả \n
re.VERBOSE      # re.X — cho phép comment trong pattern

re.findall(r"hello", "Hello World", re.IGNORECASE)   # ['Hello']

# Verbose pattern
phone_pattern = re.compile(r"""
    (\d{3})       # mã vùng
    [-\s]?
    (\d{3})       # 3 số đầu
    [-\s]?
    (\d{4})       # 4 số cuối
""", re.VERBOSE)
```

---

## 🌟 Pattern hữu ích

### Email

```python
EMAIL = r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"
```

### URL

```python
URL = r"https?://[^\s]+"
```

### Việt Nam phone

```python
VN_PHONE = r"^(0|\+84)(3|5|7|8|9)\d{8}$"
```

### IP address

```python
IP = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
```

### Date YYYY-MM-DD

```python
DATE = r"\d{4}-\d{2}-\d{2}"
```

---

## 🔧 sub() với function

```python
def upper(m):
    return m.group().upper()

re.sub(r"\b\w+\b", upper, "hello world")   # 'HELLO WORLD'

# Backreference
re.sub(r"(\w+) (\w+)", r"\2 \1", "Nhân Trần")   # 'Trần Nhân'
```

---

## ⚠️ Bẫy

### Greedy vs Lazy

```python
text = "<b>Bold</b> and <i>Italic</i>"

# Greedy (tham lam)
re.findall(r"<.+>", text)    # ['<b>Bold</b> and <i>Italic</i>']

# Lazy (lười) — thêm ?
re.findall(r"<.+?>", text)   # ['<b>', '</b>', '<i>', '</i>']
```

### Escape ký tự đặc biệt

```python
# Tìm dấu chấm thật
re.findall(r"\.", "a.b.c")   # ['.', '.']
re.escape("a.b+c")           # 'a\\.b\\+c'
```

---

## 💡 Khi nào KHÔNG dùng regex?

- Parse HTML/JSON → dùng parser chuyên dụng
- Logic phức tạp đa tầng → dùng vòng lặp + condition
- Performance critical với pattern phức tạp → cân nhắc thuật toán khác

> [!tip]
> "Some people, when confronted with a problem, think 'I know, I'll use regular expressions.' Now they have two problems."

---

## 💪 Bài tập

1. Validate email, phone Việt Nam.
2. Lấy tất cả URL từ văn bản.
3. Đổi dạng `dd/mm/yyyy` thành `yyyy-mm-dd`.
4. Tìm hashtag và mention trong tweet.
5. Parse log Apache/Nginx.

---

## 🔗 Liên kết

- [[String - Chuỗi]]
- [[Standard Library]]

#python #regex
