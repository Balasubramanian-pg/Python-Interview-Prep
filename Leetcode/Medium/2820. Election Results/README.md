---
Difficulty: Medium
Date: 2025-07-29
---

# 2820. Election Results

Status: Not started
Difficulty: Intermediate
Category: Window Function
Sub Category:
  - Group BY
Question Link: https://leetcode.com/problems/election-results
**Description**

Table: `Votes`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH ValidVotes AS (
    SELECT
        voter,
        candidate
    FROM Votes
    WHERE candidate IS NOT NULL
),
VoterVoteCounts AS (
    SELECT
        voter,
        COUNT(candidate) AS num_candidates_voted_for
    FROM ValidVotes
    GROUP BY voter
),
FractionalVotes AS (
    SELECT
        vv.candidate,
        CAST(1.0 AS DECIMAL(10, 5)) / vvc.num_candidates_voted_for AS fractional_vote
    FROM ValidVotes vv
    JOIN VoterVoteCounts vvc ON vv.voter = vvc.voter
),
CandidateTotalVotes AS (
    SELECT
        candidate,
        SUM(fractional_vote) AS total_candidate_votes
    FROM FractionalVotes
    GROUP BY candidate
),
RankedCandidates AS (
    SELECT
        candidate,
        total_candidate_votes,
        DENSE_RANK() OVER (ORDER BY total_candidate_votes DESC) as vote_rank
    FROM CandidateTotalVotes
)
SELECT
    candidate
FROM RankedCandidates
WHERE vote_rank = 1
ORDER BY candidate ASC;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
