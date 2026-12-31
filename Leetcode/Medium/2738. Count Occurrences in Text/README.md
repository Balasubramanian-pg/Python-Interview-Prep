---
Difficulty: Medium
Date: 2025-07-29
---

# 2738. Count Occurrences in Text

Status: Not started
Difficulty: Intermediate
Category: CTE
Sub Category:
  - Union
Question Link: https://leetcode.com/problems/count-occurrences-in-text
**Description**

Table: `Files`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, `UNION` to combine result sets.

### Reference SQL Solution

```sql
WITH CleanedContent AS (
    SELECT
        file_name,
        REPLACE(
            REPLACE(
                REPLACE(
                    REPLACE(
                        REPLACE(content, ',', ' '),
                    '.', ' '),
                '!', ' '),
            '?', ' '),
        ';', ' ') AS cleaned_content
    FROM Files
),
PaddedCleanedContent AS (
    SELECT
        file_name,
        ' ' || cleaned_content || ' ' AS padded_content
    FROM CleanedContent
),
FileWordCounts AS (
    SELECT
        file_name,
        (LENGTH(padded_content) - LENGTH(REPLACE(padded_content, ' bull ', ''))) / LENGTH(' bull ') AS bull_count_per_file,
        (LENGTH(padded_content) - LENGTH(REPLACE(padded_content, ' bear ', ''))) / LENGTH(' bear ') AS bear_count_per_file
    FROM PaddedCleanedContent
),
TotalWordCounts AS (
    SELECT
        SUM(bull_count_per_file) AS total_bull,
        SUM(bear_count_per_file) AS total_bear
    FROM FileWordCounts
)
SELECT
    'bull' AS word,
    total_bull AS count
FROM TotalWordCounts

UNION ALL

SELECT
    'bear' AS word,
    total_bear AS count
FROM TotalWordCounts;
```

### Edge Cases & Review Notes

- Check rounding precision and guard against division by zero on empty groups.
