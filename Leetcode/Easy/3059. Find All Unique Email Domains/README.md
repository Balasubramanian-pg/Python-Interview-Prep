---
Difficulty: Easy
Date: 2025-07-29
---

# 3059. Find All Unique Email Domains

## Unique Email Domain Analysis

## Overview

> [!NOTE]  
> This problem demonstrates how to extract and analyze email domains in SQL, focusing on `.com` domains with counting and sorting.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Emails table contains email addresses that we'll parse to extract domain information.

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    REGEXP_EXTRACT(email, r'@(.+)$') AS email_domain,
    COUNT(*) AS count
FROM Emails
WHERE REGEXP_EXTRACT(email, r'@(.+)$') LIKE '%.com'
GROUP BY email_domain
ORDER BY email_domain;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
