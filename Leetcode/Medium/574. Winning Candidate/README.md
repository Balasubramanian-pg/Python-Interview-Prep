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

*Solution coming soon.*
