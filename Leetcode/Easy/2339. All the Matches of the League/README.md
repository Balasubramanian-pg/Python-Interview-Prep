---
Difficulty: Easy
Date: 2025-07-29
---

# 2339. All the Matches of the League

Status: Not started
Difficulty: Easy
Pattern Group: Sports Analytics
Category: Self Join
Sub Category:
  - Cross Join
Question Link: https://leetcode.com/problems/all-the-matches-of-the-league
**Description**

Table: `Teams`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results.

### Reference SQL Solution

```sql
-- We need to find all possible match combinations between teams
-- Each pair of teams plays twice: once with team A as home and team B as away, and vice versa
-- For n teams, there will be n*(n-1) total matches
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
