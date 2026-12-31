---
Difficulty: Medium
Date: 2025-07-29
---

# 574. Winning Candidate

## Write your MySQL query statement below
SELECT
    Name
FROM
    (
        SELECT
            CandidateId AS id
        FROM Vote
        GROUP BY CandidateId
        ORDER BY COUNT(id) DESC
        LIMIT 1
    ) AS t
    INNER JOIN Candidate AS c ON t.id = c.id;

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, table joins to combine related entities, `GROUP BY` aggregation.

### Reference SQL Solution

```sql
WITH VoteCounts AS (
    SELECT candidateId, COUNT(*) as vote_count
    FROM Vote
    GROUP BY candidateId
),
MaxVotes AS (
    SELECT MAX(vote_count) as max_count
    FROM VoteCounts
)
SELECT c.name
FROM Candidate c
JOIN VoteCounts v ON c.id = v.candidateId
JOIN MaxVotes m ON v.vote_count = m.max_count;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
