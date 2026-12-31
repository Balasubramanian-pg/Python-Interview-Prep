---
Difficulty: Easy
Date: 2025-07-29
---

# 1677. Product's Worth Over Invoices

## Problem Summary

We need to calculate the total amount due (rest), paid, canceled, and refunded for each product across all invoices, and return the results ordered by product name.

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.
