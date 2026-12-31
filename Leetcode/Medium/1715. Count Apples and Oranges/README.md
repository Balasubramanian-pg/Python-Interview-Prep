---
Difficulty: Medium
Date: 2025-07-29
---

# 1715. Count Apples and Oranges

## Problem Summary

We need to calculate the total number of apples and oranges in all boxes. If a box contains a chest, we also need to include the fruits in that chest in our count.

Let's build the solution incrementally:

### Step 1: Start with a left join of Boxes and Chests

```SQL
SELECT
    b.box_id,
    b.chest_id,
    b.apple_count AS box_apples,
    b.orange_count AS box_oranges,
    c.apple_count AS chest_apples,
    c.orange_count AS chest_oranges
FROM
    Boxes b
LEFT JOIN
    Chests c ON b.chest_id = c.chest_id;
```

Explanation: This gives us all boxes with their corresponding chest information. We use a LEFT JOIN to ensure that boxes without chests are still included in the result.

### Step 2: Calculate the total fruits for each box

```SQL
SELECT
    b.box_id,
    b.apple_count + COALESCE(c.apple_count, 0) AS total_apples,
    b.orange_count + COALESCE(c.orange_count, 0) AS total_oranges
FROM
    Boxes b
LEFT JOIN
    Chests c ON b.chest_id = c.chest_id;
```

Explanation: Now for each box, we're calculating the total number of apples and oranges by adding the fruits in the box and the fruits in the chest (if any). The COALESCE function ensures that if there's no chest (NULL values), we add 0 instead.

### Step 3: Sum up the totals across all boxes

```SQL
SELECT
    SUM(b.apple_count + COALESCE(c.apple_count, 0)) AS apple_count,
    SUM(b.orange_count + COALESCE(c.orange_count, 0)) AS orange_count
FROM
    Boxes b
LEFT JOIN
    Chests c ON b.chest_id = c.chest_id;
```

Explanation: Finally, we sum up the total apples and oranges across all boxes to get our final result. This gives us the total number of each fruit type as required.

## Solution

*Solution coming soon.*
