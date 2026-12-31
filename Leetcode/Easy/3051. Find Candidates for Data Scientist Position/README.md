---
Difficulty: Easy
Date: 2025-07-29
---

# 3051. Find Candidates for Data Scientist Position

## Identifying Qualified Data Scientist Candidates

## Overview

> [!NOTE]  
> This problem requires identifying candidates who possess all three specified technical skills for a Data Scientist position.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Candidates table contains a many-to-many relationship between candidates and their skills.

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT DISTINCT c1.candidate_id
FROM Candidates c1
WHERE EXISTS (SELECT 1 FROM Candidates c2 WHERE c2.candidate_id = c1.candidate_id AND c2.skill = 'Python')
  AND EXISTS (SELECT 1 FROM Candidates c3 WHERE c3.candidate_id = c1.candidate_id AND c3.skill = 'Tableau')
  AND EXISTS (SELECT 1 FROM Candidates c4 WHERE c4.candidate_id = c1.candidate_id AND c4.skill = 'PostgreSQL')
ORDER BY c1.candidate_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
