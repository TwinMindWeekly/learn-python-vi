---
tags:
  - python
  - library
  - numpy
  - data-science
created: 2026-05-03
---

# 🔢 NumPy

[[MOC - Học Python|← Trang chủ]]

> [!info] NumPy là gì?
> Thư viện cho **mảng đa chiều** (ndarray) và phép toán số học **vector hóa** — nền tảng của Pandas, scikit-learn, PyTorch.

---

## 📥 Cài đặt

```bash
pip install numpy
```

```python
import numpy as np
```

---

## 🎬 Tạo array

```python
np.array([1, 2, 3])                    # 1D
np.array([[1, 2], [3, 4]])             # 2D

np.zeros((3, 3))                       # toàn 0
np.ones((2, 4))                        # toàn 1
np.full((2, 2), 7)                     # toàn giá trị
np.eye(3)                              # ma trận đơn vị
np.arange(0, 10, 2)                    # [0, 2, 4, 6, 8]
np.linspace(0, 1, 5)                   # 5 số đều nhau từ 0 đến 1

np.random.rand(3, 3)                   # uniform [0, 1)
np.random.randn(3, 3)                  # normal
np.random.randint(0, 10, (2, 3))       # int trong [0, 10)
```

---

## 🎯 Thuộc tính

```python
a = np.array([[1, 2, 3], [4, 5, 6]])

a.shape       # (2, 3)
a.ndim        # 2
a.size        # 6
a.dtype       # dtype('int64')
a.T           # transpose
```

---

## 🎨 Indexing & Slicing

```python
a = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

a[0, 1]              # 2
a[0]                 # [1, 2, 3] — hàng 0
a[:, 1]              # [2, 5, 8] — cột 1
a[1:, 1:]            # [[5, 6], [8, 9]]
a[::-1]              # đảo hàng

# Boolean indexing
mask = a > 5
a[mask]              # [6, 7, 8, 9]
a[a > 5] = 0

# Fancy indexing
a[[0, 2]]            # hàng 0 và 2
a[[0, 1], [1, 2]]    # phần tử (0,1) và (1,2)
```

---

## ➗ Phép toán vector hóa

```python
a = np.array([1, 2, 3, 4])
b = np.array([10, 20, 30, 40])

a + b                # [11, 22, 33, 44]
a * 2                # [2, 4, 6, 8]
a ** 2               # [1, 4, 9, 16]
np.sqrt(a)
np.exp(a)
np.log(a)
np.sin(a)

# Broadcasting
m = np.array([[1, 2, 3], [4, 5, 6]])
m + np.array([10, 20, 30])
# [[11, 22, 33], [14, 25, 36]]
```

---

## 📊 Aggregation

```python
a = np.array([[1, 2, 3], [4, 5, 6]])

a.sum()              # 21
a.mean()             # 3.5
a.std()              # độ lệch chuẩn
a.min(), a.max()
a.argmin(), a.argmax()  # vị trí min/max

# Theo trục
a.sum(axis=0)        # [5, 7, 9] — tổng cột
a.sum(axis=1)        # [6, 15] — tổng hàng
```

---

## 🔄 Reshape & Transform

```python
a = np.arange(12)
a.reshape(3, 4)
a.reshape(-1, 4)     # -1 = tự tính

# Thêm/giảm chiều
a[np.newaxis, :]     # 1D → 2D
a.flatten()
a.ravel()

# Concatenate
np.concatenate([a, b])
np.vstack([a, b])    # ghép dọc
np.hstack([a, b])    # ghép ngang

# Split
np.split(a, 3)
```

---

## 🧮 Đại số tuyến tính

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

A @ B                # nhân ma trận
np.dot(A, B)
A * B                # nhân từng phần tử

np.linalg.inv(A)     # nghịch đảo
np.linalg.det(A)     # định thức
np.linalg.eig(A)     # eigenvalue
np.linalg.solve(A, np.array([1, 2]))   # giải Ax = b
```

---

## 🎲 Random

```python
np.random.seed(42)

np.random.rand(3, 3)            # uniform [0, 1)
np.random.randn(3, 3)           # normal (μ=0, σ=1)
np.random.normal(10, 2, 100)    # μ=10, σ=2
np.random.choice([1, 2, 3], size=5, p=[0.5, 0.3, 0.2])
np.random.permutation(10)
```

---

## 💾 I/O

```python
np.save("data.npy", a)
loaded = np.load("data.npy")

np.savetxt("data.csv", a, delimiter=",")
loaded = np.loadtxt("data.csv", delimiter=",")
```

---

## ⚡ Performance: Tại sao NumPy nhanh?

```python
# Pure Python
result = [x**2 for x in range(1_000_000)]   # ~0.1s

# NumPy
arr = np.arange(1_000_000)
result = arr ** 2                           # ~0.001s — 100x nhanh hơn
```

Lý do:
- Implement bằng C
- Vectorization (SIMD)
- Lưu trong bộ nhớ liên tục

> [!tip] Quy tắc
> Tránh `for` loop khi xử lý NumPy array. Dùng phép toán vector hóa.

---

## 💪 Bài tập

1. Tạo ma trận 5x5 ngẫu nhiên, chuẩn hóa về [0, 1].
2. Tính độ tương đồng cosine giữa 2 vector.
3. Implement Linear Regression bằng NumPy.
4. Đọc CSV → numpy array, tính thống kê cơ bản.

---

## 🔗 Liên kết

- [[Pandas]]
- [[Standard Library]]

#python #numpy
