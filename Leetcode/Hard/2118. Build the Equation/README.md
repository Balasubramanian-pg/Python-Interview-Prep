---
Difficulty: Hard
Date: 2025-07-29
---

# 2118. Build the Equation

## Problem Understanding

In plain English, we need to:

1. Create an equation string from terms in a table
2. Each term has a power and a factor
3. Format each term as "+factorX^power" or "-factorX^power" (using absolute value of factor)
4. Special cases: if power=1, omit "^power"; if power=0, omit "X^power"
5. Terms must be in descending order of power
6. The equation ends with "=0"

Let's build the solution incrementally:

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH UniqueTerms AS (
    SELECT
        power,
        -- Select only one factor per power (you could use MAX, MIN, SUM, etc. depending on requirements)
        MAX(factor) AS factor
    FROM Terms
    GROUP BY power
)

SELECT CONCAT(
        GROUP_CONCAT(
            CASE
                WHEN power = 0 THEN CASE
                                      WHEN factor > 0 THEN CONCAT('+', factor)
                                      WHEN factor < 0 THEN CONCAT('-', ABS(factor))
                                   END
                WHEN power = 1 THEN CASE
                                      WHEN factor > 0 THEN CONCAT('+', factor, 'X')
                                      WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X')
                                   END
                ELSE CASE
                        WHEN factor > 0 THEN CONCAT('+', factor, 'X^', power)
                        WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X^', power)
                     END
            END
            ORDER BY power DESC SEPARATOR ''
        ), '=0'
    ) AS equation
FROM UniqueTerms;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
