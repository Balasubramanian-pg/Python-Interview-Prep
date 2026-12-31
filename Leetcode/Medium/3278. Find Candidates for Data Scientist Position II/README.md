---
Difficulty: Medium
Date: 2025-07-29
---

# 3278. Find Candidates for Data Scientist Position II

Status: Not started
Difficulty: Intermediate
Pattern Group: Selection Based on Calculation
Category: CTE
Sub Category:
  - Case
Question Link: https://leetcode.com/problems/find-candidates-for-data-scientist-position-ii
**Description**

Table: `Candidates`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `HAVING` to filter aggregated groups, `CASE WHEN` conditional logic, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CandidateProjectMatches AS (
    SELECT
        p.project_id,
        c.candidate_id,
        p.skill,
        c.proficiency,
        p.importance
    FROM
        Projects p
    JOIN
        Candidates c ON p.skill = c.skill
),
CandidateScores AS (
    SELECT
        project_id,
        candidate_id,
        SUM(
            CASE
                WHEN proficiency > importance THEN 10
                WHEN proficiency < importance THEN -5
                ELSE 0
            END
        ) + 100 AS score
    FROM
        CandidateProjectMatches
    GROUP BY
        project_id, candidate_id
),
RequiredSkills AS (
    SELECT
        p.project_id,
        c.candidate_id
    FROM
        Projects p
    JOIN
        Candidates c ON p.skill = c.skill
    GROUP BY
        p.project_id, c.candidate_id
    HAVING
        COUNT(DISTINCT p.skill) = (SELECT COUNT(DISTINCT skill) FROM Projects WHERE project_id = p.project_id)
),
RankedCandidates AS (
    SELECT
        cs.project_id,
        cs.candidate_id,
        cs.score,
        RANK() OVER (PARTITION BY cs.project_id ORDER BY cs.score DESC, cs.candidate_id ASC) AS rank
    FROM
        CandidateScores cs
    JOIN
        RequiredSkills rs ON cs.project_id = rs.project_id AND cs.candidate_id = rs.candidate_id
)
SELECT
    project_id,
    candidate_id,
    score
FROM
    RankedCandidates
WHERE
    rank = 1
ORDER BY
    project_id ASC;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Keep row-level filters in `WHERE` and group-level filters in `HAVING`.
- Confirm tie-breaker sort columns and directions match the specification.
