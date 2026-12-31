---
Difficulty: Medium
Date: 2025-07-29
---

# 2041. Accepted Candidates From the Interviews

## Problem Understanding

This problem asks us to find candidates who meet two conditions:

1. Have at least two years of experience
2. The sum of their interview scores is strictly greater than 15

Let's build the solution incrementally.

## Solution

### Approach

The reference SQL query solves this problem using table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
SELECT c.candidate_id
FROM Candidates c
JOIN (
    SELECT interview_id, SUM(score) AS total_score
    FROM Rounds
    GROUP BY interview_id
) r ON c.interview_id = r.interview_id
WHERE c.years_of_exp >= 2 AND r.total_score > 15
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
