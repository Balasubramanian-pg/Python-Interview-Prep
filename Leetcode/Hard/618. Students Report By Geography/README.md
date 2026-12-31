---
Difficulty: Hard
Date: 2025-07-29
---

# 618. Students Report By Geography

## Pivoting Student Continents

Let me solve this problem step by step, sharing my thought process as I work through it.

## Solution

### Approach

The reference SQL query solves this problem using window functions for ranking or row-to-row comparisons, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
-- Pseudocode for temporary table approach
    CREATE TEMPORARY TABLE ranked_students AS
    SELECT
        name,
        continent,
        ROW_NUMBER() OVER (PARTITION BY continent ORDER BY name) AS position
    FROM Student;
    
    SELECT
        MAX(IF(continent = 'America', name, NULL)) AS 'America',
        MAX(IF(continent = 'Asia', name, NULL)) AS 'Asia',
        MAX(IF(continent = 'Europe', name, NULL)) AS 'Europe'
    FROM ranked_students
    GROUP BY position;
    
    DROP TEMPORARY TABLE ranked_students;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
