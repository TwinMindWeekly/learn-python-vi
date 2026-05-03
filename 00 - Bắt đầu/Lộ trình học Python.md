---
tags:
  - python
  - roadmap
  - bắt-đầu
created: 2026-05-03
status: 📚 Đang học
---

# 🗺️ Lộ trình học Python

> [!abstract] Tổng quan
> Lộ trình học Python từ zero đến hero, chia thành 4 giai đoạn rõ ràng với thời gian dự kiến.

[[MOC - Học Python|← Quay lại Trang chủ]]

---

## 📍 Giai đoạn 1: Nền tảng (2-4 tuần)

> [!success] Mục tiêu
> Nắm được cú pháp cơ bản và viết được các chương trình đơn giản

- [ ] [[Cài đặt Python]] và [[Công cụ phát triển|IDE]]
- [ ] [[Biến và Kiểu dữ liệu]]
- [ ] [[Toán tử]]
- [ ] [[Câu lệnh điều kiện]] (`if/elif/else`)
- [ ] [[Vòng lặp]] (`for`, `while`)
- [ ] [[Input và Output]]
- [ ] [[String - Chuỗi]]
- [ ] [[List - Danh sách]], [[Tuple - Bộ]]
- [ ] [[Dictionary - Từ điển]], [[Set - Tập hợp]]

**Bài tập đề xuất:** Máy tính bỏ túi, FizzBuzz, đoán số, quản lý todo trên CLI.

---

## 📍 Giai đoạn 2: Trung cấp (4-6 tuần)

> [!success] Mục tiêu
> Viết được code sạch, tái sử dụng và xử lý được lỗi

- [ ] [[Hàm - Function]] và [[Lambda Function]]
- [ ] [[Module và Package]]
- [ ] [[Xử lý lỗi - Exception]]
- [ ] [[Làm việc với File]] (text, JSON, CSV)
- [ ] [[Comprehension]] (list/dict/set)
- [ ] [[Class và Object]]
- [ ] [[Kế thừa - Inheritance]]
- [ ] [[Magic Methods]]

**Bài tập đề xuất:** Hệ thống quản lý sinh viên (OOP), web scraper đơn giản, CLI tool đọc/ghi JSON.

---

## 📍 Giai đoạn 3: Nâng cao (6-8 tuần)

> [!success] Mục tiêu
> Hiểu sâu các tính năng đặc trưng của Python và viết code Pythonic

- [ ] [[Decorator]]
- [ ] [[Generator]] và [[Iterator]]
- [ ] [[Context Manager]]
- [ ] [[Type Hints]]
- [ ] [[Async và Await]]
- [ ] [[Regular Expression]]
- [ ] [[Testing với pytest]]
- [ ] [[Debugging]]

**Bài tập đề xuất:** Decorator tự viết (timing, retry, cache), API client async, test coverage 80%+.

---

## 📍 Giai đoạn 4: Chuyên sâu (liên tục)

> [!success] Mục tiêu
> Áp dụng Python vào lĩnh vực cụ thể: Web, Data, AI...

### Web Development
- [ ] [[FastAPI]] hoặc [[Django cơ bản]]
- [ ] REST API
- [ ] Database (SQLAlchemy, Django ORM)

### Data & AI
- [ ] [[NumPy]]
- [ ] [[Pandas]]
- [ ] Matplotlib, Seaborn
- [ ] Scikit-learn, PyTorch

### Automation
- [ ] [[Requests - HTTP]]
- [ ] BeautifulSoup, Selenium
- [ ] Schedule, Celery

---

## 🧭 Sơ đồ phụ thuộc

```mermaid
graph TD
    A[Cú pháp cơ bản] --> B[Cấu trúc dữ liệu]
    B --> C[Hàm & Module]
    C --> D[OOP]
    C --> E[Xử lý File/Lỗi]
    D --> F[Decorator/Generator]
    E --> F
    F --> G[Async/Type Hints]
    G --> H[Web/Data/AI]
```

---

## 🎯 Checkpoint

> [!question] Khi nào biết mình đã sẵn sàng cho giai đoạn tiếp theo?
> - **Giai đoạn 1 → 2:** Tự giải được 50+ bài tập trên Codewars/HackerRank kata 7-8.
> - **Giai đoạn 2 → 3:** Hoàn thành 1 dự án OOP có ít nhất 5 class và xử lý lỗi đầy đủ.
> - **Giai đoạn 3 → 4:** Viết được test với coverage 80%+ và hiểu rõ decorator/generator.

---

## 🔗 Liên kết

- [[MOC - Học Python]]
- [[Best Practices]]
- [[Ý tưởng dự án]]

#python #roadmap
