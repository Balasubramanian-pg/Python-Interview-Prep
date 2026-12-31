---
Difficulty: Medium
Date: 2025-07-29
---

# 585. Investments in 2016

## Problem

Sum the `tiv_2016` values (rounded to **2 decimal places**) for all policyholders who:
1. Share the same `tiv_2015` value as **at least one other policyholder**.
2. Are located in a **unique city** (`(lat, lon)` pair does not match any other policyholder).

**Table:**
- **`Insurance`**: `pid` (`int`, PK), `tiv_2015` (`float`), `tiv_2016` (`float`), `lat` (`float`), `lon` (`float`)

**Output:**
Return `tiv_2016`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `HAVING` to filter aggregated groups.
