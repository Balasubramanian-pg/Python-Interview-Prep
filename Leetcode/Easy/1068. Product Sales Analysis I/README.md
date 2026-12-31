---
Difficulty: Easy
Date: 2025-07-29
---

# 1068. Product Sales Analysis I

Status: Not started
Difficulty: Easy
Question Link: https://leetcode.com/problems/product-sales-analysis-i/
Table: `Sales`

## Solution

# Python Solution — Product Sales Analysis I (LeetCode 1068)

Here are three ways to do it in Python. Pick whichever fits your setup.

---

## Option 1: pandas (most common for LeetCode-style Python)

```python
import pandas as pd

def sales_analysis(sales: pd.DataFrame, product: pd.DataFrame) -> pd.DataFrame:
    # Merge Sales with Product on product_id (like SQL JOIN)
    merged = sales.merge(product, on="product_id", how="inner")
    # Keep only the required columns, in the required order
    return merged[["product_name", "year", "price"]]
```

**How it works:**
- `sales.merge(product, on="product_id", how="inner")` is the pandas equivalent of `JOIN ... ON product_id`.
- We select only `product_name`, `year`, `price` and drop `sale_id`, `product_id`, `quantity`.

**Test with the example:**

```python
sales = pd.DataFrame({
    "sale_id":    [1, 2, 7],
    "product_id": [100, 100, 200],
    "year":       [2008, 2009, 2011],
    "quantity":   [10, 12, 15],
    "price":      [5000, 5000, 9000],
})

product = pd.DataFrame({
    "product_id":   [100, 200, 300],
    "product_name": ["Nokia", "Apple", "Samsung"],
})

print(sales_analysis(sales, product))
```

**Output:**
```
  product_name  year  price
0        Nokia  2008   5000
1        Nokia  2009   5000
2        Apple  2011   9000
```

---

## Option 2: Pure Python (no libraries)

```python
def sales_analysis(sales, product):
    # Build a lookup dict: product_id -> product_name
    name_by_id = {p["product_id"]: p["product_name"] for p in product}

    result = []
    for s in sales:
        result.append({
            "product_name": name_by_id.get(s["product_id"]),
            "year":  s["year"],
            "price": s["price"],
        })
    return result
```

**Example data:**

```python
sales = [
    {"sale_id": 1, "product_id": 100, "year": 2008, "quantity": 10, "price": 5000},
    {"sale_id": 2, "product_id": 100, "year": 2009, "quantity": 12, "price": 5000},
    {"sale_id": 7, "product_id": 200, "year": 2011, "quantity": 15, "price": 9000},
]

product = [
    {"product_id": 100, "product_name": "Nokia"},
    {"product_id": 200, "product_name": "Apple"},
    {"product_id": 300, "product_name": "Samsung"},
]

for row in sales_analysis(sales, product):
    print(row)
```

**Output:**
```
{'product_name': 'Nokia', 'year': 2008, 'price': 5000}
{'product_name': 'Nokia', 'year': 2009, 'price': 5000}
{'product_name': 'Apple', 'year': 2011, 'price': 9000}
```

This is O(N + M) — build the dict once, then one pass over `sales`.

---

## Option 3: Running the SQL through Python (SQLite)

If you specifically want to keep the SQL logic but run it from Python:

```python
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()

cur.executescript("""
CREATE TABLE Sales (
    sale_id INT, product_id INT, year INT, quantity INT, price INT
);
CREATE TABLE Product (
    product_id INT, product_name TEXT
);

INSERT INTO Sales VALUES
    (1, 100, 2008, 10, 5000),
    (2, 100, 2009, 12, 5000),
    (7, 200, 2011, 15, 9000);

INSERT INTO Product VALUES
    (100, 'Nokia'),
    (200, 'Apple'),
    (300, 'Samsung');
""")

cur.execute("""
    SELECT p.product_name, s.year, s.price
    FROM Sales s
    JOIN Product p ON s.product_id = p.product_id
""")

for row in cur.fetchall():
    print(row)
```

**Output:**
```
('Nokia', 2008, 5000)
('Nokia', 2009, 5000)
('Apple', 2011, 9000)
```
