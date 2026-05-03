---
tags:
  - python
  - library
  - pandas
  - data-science
created: 2026-05-03
---

# 🐼 Pandas

[[MOC - Học Python|← Trang chủ]]

> [!info] Pandas là gì?
> Thư viện cho **DataFrame** (giống Excel/SQL) — chuẩn de-facto cho data analysis trong Python.

---

## 📥 Cài đặt

```bash
pip install pandas
```

```python
import pandas as pd
import numpy as np
```

---

## 🎬 Series & DataFrame

```python
# Series — 1D
s = pd.Series([1, 2, 3, 4], index=["a", "b", "c", "d"])

# DataFrame — 2D
df = pd.DataFrame({
    "name": ["An", "Bình", "Châu"],
    "age": [25, 30, 22],
    "city": ["HN", "HCM", "DN"],
})
```

---

## 📥 Đọc dữ liệu

```python
df = pd.read_csv("data.csv")
df = pd.read_csv("data.csv", encoding="utf-8", sep=",")
df = pd.read_excel("data.xlsx", sheet_name=0)
df = pd.read_json("data.json")
df = pd.read_sql("SELECT * FROM users", connection)
df = pd.read_parquet("data.parquet")
df = pd.read_html("https://...")     # tất cả table HTML
```

---

## 🔍 Khám phá dữ liệu

```python
df.head()              # 5 dòng đầu
df.head(10)
df.tail()
df.sample(5)           # 5 dòng ngẫu nhiên

df.shape               # (rows, cols)
df.info()              # kiểu, null count
df.describe()          # thống kê
df.dtypes
df.columns
df.index

df.isnull().sum()      # số NaN từng cột
df.duplicated().sum()
```

---

## 🎯 Truy cập

```python
# Cột
df["name"]
df[["name", "age"]]
df.name                # nếu tên hợp lệ Python

# Hàng
df.iloc[0]             # theo index số
df.iloc[0:3]
df.loc[0, "name"]      # theo nhãn
df.loc[df["age"] > 25]

# Cell
df.at[0, "name"]
df.iat[0, 0]
```

---

## 🎨 Filter & Query

```python
df[df["age"] > 25]
df[(df["age"] > 25) & (df["city"] == "HN")]
df[df["city"].isin(["HN", "HCM"])]
df[df["name"].str.contains("An")]

# Query (đẹp hơn)
df.query("age > 25 and city == 'HN'")
df.query("name.str.startswith('A')")
```

---

## ➕ Thêm/sửa cột

```python
df["full_name"] = df["name"] + " - " + df["city"]
df["age_doubled"] = df["age"] * 2

# Apply function
df["age_group"] = df["age"].apply(lambda x: "old" if x > 25 else "young")

# Map values
df["city_full"] = df["city"].map({"HN": "Hà Nội", "HCM": "Hồ Chí Minh"})

# Chained: assign
df = df.assign(
    age_squared=lambda x: x["age"] ** 2,
    label=lambda x: x["name"] + "_" + x["city"],
)
```

---

## 🗑️ Xóa

```python
df.drop("col", axis=1)             # cột
df.drop([0, 1], axis=0)            # hàng
df.drop_duplicates()
df.dropna()                        # xóa NaN
df.dropna(subset=["age"])          # chỉ check cột age
```

---

## 🔄 Xử lý NaN

```python
df.isnull()
df.notnull()
df.fillna(0)
df.fillna({"age": 0, "city": "unknown"})
df["age"].fillna(df["age"].mean())
df.fillna(method="ffill")          # forward fill
df.fillna(method="bfill")
```

---

## 📊 Aggregation

```python
df["age"].mean()
df["age"].sum()
df["age"].min(), df["age"].max()
df["age"].std()
df["age"].count()
df["age"].nunique()
df["city"].value_counts()

df.agg({"age": "mean", "name": "count"})
```

---

## 🔄 GroupBy

```python
# Trung bình tuổi theo thành phố
df.groupby("city")["age"].mean()

# Nhiều aggregation
df.groupby("city").agg({
    "age": ["mean", "min", "max"],
    "name": "count",
})

# Group nhiều cột
df.groupby(["city", "age_group"]).size()

# Apply custom
df.groupby("city").apply(lambda g: g.sort_values("age").head(2))
```

---

## 🔃 Sort

```python
df.sort_values("age")
df.sort_values("age", ascending=False)
df.sort_values(["city", "age"], ascending=[True, False])
df.sort_index()
```

---

## 🤝 Merge & Join

```python
# Inner join
pd.merge(df1, df2, on="user_id")
pd.merge(df1, df2, on="user_id", how="left")    # left/right/outer
pd.merge(df1, df2, left_on="uid", right_on="id")

# Concat
pd.concat([df1, df2], axis=0)         # ghép hàng
pd.concat([df1, df2], axis=1)         # ghép cột
```

---

## 🔀 Pivot

```python
# Pivot
df.pivot(index="date", columns="city", values="sales")

# Pivot table với aggregation
df.pivot_table(
    index="city",
    columns="month",
    values="sales",
    aggfunc="sum",
)

# Melt (ngược pivot)
df.melt(id_vars=["id"], value_vars=["sales_jan", "sales_feb"])
```

---

## 📅 Datetime

```python
df["date"] = pd.to_datetime(df["date"])

df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day_of_week"] = df["date"].dt.day_name()

# Filter theo ngày
df[df["date"] > "2026-01-01"]
df[df["date"].dt.month == 5]

# Resample (theo thời gian)
df.set_index("date").resample("M")["sales"].sum()   # tổng theo tháng
```

---

## 📤 Lưu

```python
df.to_csv("out.csv", index=False, encoding="utf-8")
df.to_excel("out.xlsx", index=False)
df.to_json("out.json", orient="records", force_ascii=False)
df.to_parquet("out.parquet")
df.to_sql("table_name", connection, if_exists="replace")
```

---

## ⚡ Tips

### Method chaining (Pythonic)

```python
result = (
    df
    .query("age > 18")
    .assign(age_group=lambda x: pd.cut(x["age"], [0, 30, 60, 100]))
    .groupby("age_group")
    .agg(avg_score=("score", "mean"), count=("score", "count"))
    .sort_values("avg_score", ascending=False)
)
```

### Performance

```python
# ❌ Slow — apply
df["new"] = df.apply(lambda x: x["a"] + x["b"], axis=1)

# ✅ Fast — vectorized
df["new"] = df["a"] + df["b"]
```

---

## 💪 Bài tập

1. Đọc CSV bán hàng → tổng doanh thu theo tháng.
2. Top 10 sản phẩm bán chạy nhất.
3. Phân tích tỷ lệ churn user theo cohort.
4. Merge 2 file: orders + users → báo cáo.

---

## 🔗 Liên kết

- [[NumPy]]
- [[Standard Library]]

#python #pandas
