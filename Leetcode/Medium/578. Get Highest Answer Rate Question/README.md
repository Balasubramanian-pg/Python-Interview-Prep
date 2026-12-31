---
Difficulty: Medium
Date: 2025-07-29
---

# 578. Get Highest Answer Rate Question

Status: Done
Difficulty: Intermediate
Pattern Group: Conditional Aggregation
Category: Window Function
Sub Category:
  - CTE
  - Limit Clause
  - Order BY
  - Partition BY
**Description**

Table: `SurveyLog`

## Solution

### Approach

The reference SQL query solves this problem using `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
        question_id AS survey_log
    FROM SurveyLog
    GROUP BY question_id
    ORDER BY
        SUM(action = 'answer') / SUM(action = 'show') DESC,
        question_id
    LIMIT 1;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Confirm tie-breaker sort columns and directions match the specification.
