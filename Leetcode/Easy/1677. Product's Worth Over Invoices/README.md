---
Difficulty: Easy
Date: 2025-07-29
---

# 1677. Product's Worth Over Invoices

## Problem Summary

We need to calculate the total amount due (rest), paid, canceled, and refunded for each product across all invoices, and return the results ordered by product name.

Let's build the solution incrementally:

### Step 1: Start with a basic join between Product and Invoice tables

```SQL
SELECT
    p.name,
    i.rest,
    i.paid,
    i.canceled,
    i.refunded
FROM
    Product p
JOIN
    Invoice i ON p.product_id = i.product_id;
```

Explanation: This gives us all invoices with their corresponding product names. Now we can see each individual invoice record with the product name instead of just the product_id.

### Step 2: Group by product name and sum the amounts

```SQL
SELECT
    p.name,
    SUM(i.rest) AS rest,
    SUM(i.paid) AS paid,
    SUM(i.canceled) AS canceled,
    SUM(i.refunded) AS refunded
FROM
    Product p
JOIN
    Invoice i ON p.product_id = i.product_id
GROUP BY
    p.name;
```

Explanation: By grouping the results by product name and using the SUM function, we're calculating the total amount for each category (rest, paid, canceled, refunded) across all invoices for each product.

### Step 3: Add the ORDER BY clause to sort by product name

```SQL
SELECT
    p.name,
    SUM(i.rest) AS rest,
    SUM(i.paid) AS paid,
    SUM(i.canceled) AS canceled,
    SUM(i.refunded) AS refunded
FROM
    Product p
JOIN
    Invoice i ON p.product_id = i.product_id
GROUP BY
    p.name
ORDER BY
    p.name;
```

Explanation: We added the ORDER BY clause to sort the results alphabetically by product name as required in the problem statement.

### Step 4: Handle products with no invoices (if any)

```SQL
SELECT
    p.name,
    COALESCE(SUM(i.rest), 0) AS rest,
    COALESCE(SUM(i.paid), 0) AS paid,
    COALESCE(SUM(i.canceled), 0) AS canceled,
    COALESCE(SUM(i.refunded), 0) AS refunded
FROM
    Product p
LEFT JOIN
    Invoice i ON p.product_id = i.product_id
GROUP BY
    p.name
ORDER BY
    p.name;
```

Explanation: We changed the JOIN to a LEFT JOIN to include products that might not have any invoices. The COALESCE function ensures that if a product has no invoices (which would result in NULL values after the aggregation), we display 0 instead.

## Solution

*Solution coming soon.*
