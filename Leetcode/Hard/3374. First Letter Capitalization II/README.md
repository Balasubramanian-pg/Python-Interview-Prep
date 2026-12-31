---
Difficulty: Hard
Date: 2025-07-29
---

# 3374. First Letter Capitalization II

## Problem

Transform each word (maximal non-space sequence) in `content_text`:
- If it starts with a non-English letter, leave it unchanged.
- If it consists of English-letter parts joined by hyphens (`-`), capitalize the first letter of each part and lowercase the rest (e.g., `QUICK-brown` → `Quick-Brown`).
- Otherwise, capitalize the first letter and lowercase the remaining English letters (keeping special characters unchanged).

**Table:**
- **`user_content`**: `content_id` (`int`, PK), `content_text` (`varchar`)

**Output:**
Return `content_id`, `original_text`, and `converted_text`.

## Solution

### Approach

Split `content_text` into words using a recursive CTE, transform each word (skipping words starting with non-letters, capitalizing each hyphen-delimited part otherwise), and reassemble with `GROUP_CONCAT`.

### Reference SQL Solution

```sql
WITH RECURSIVE SplitWords AS (
    SELECT
        content_id,
        content_text,
        1 AS pos,
        SUBSTRING_INDEX(content_text, ' ', 1) AS word,
        CASE
            WHEN LOCATE(' ', content_text) > 0
            THEN SUBSTRING(content_text, LOCATE(' ', content_text) + 1)
            ELSE ''
        END AS rest
    FROM user_content
    UNION ALL
    SELECT
        content_id,
        content_text,
        pos + 1,
        SUBSTRING_INDEX(rest, ' ', 1),
        CASE
            WHEN LOCATE(' ', rest) > 0
            THEN SUBSTRING(rest, LOCATE(' ', rest) + 1)
            ELSE ''
        END
    FROM SplitWords
    WHERE rest != ''
),
SplitHyphen AS (
    SELECT
        content_id,
        content_text,
        pos,
        word,
        1 AS hpos,
        SUBSTRING_INDEX(word, '-', 1) AS part,
        CASE
            WHEN LOCATE('-', word) > 0
            THEN SUBSTRING(word, LOCATE('-', word) + 1)
            ELSE ''
        END AS hrest
    FROM SplitWords
    UNION ALL
    SELECT
        content_id,
        content_text,
        pos,
        word,
        hpos + 1,
        SUBSTRING_INDEX(hrest, '-', 1),
        CASE
            WHEN LOCATE('-', hrest) > 0
            THEN SUBSTRING(hrest, LOCATE('-', hrest) + 1)
            ELSE ''
        END
    FROM SplitHyphen
    WHERE hrest != ''
),
FixedWords AS (
    SELECT
        content_id,
        content_text,
        pos,
        CASE
            WHEN word REGEXP '^[^A-Za-z]' THEN word
            ELSE GROUP_CONCAT(
                CONCAT(UPPER(LEFT(part, 1)), LOWER(SUBSTRING(part, 2)))
                ORDER BY hpos SEPARATOR '-'
            )
        END AS new_word
    FROM SplitHyphen
    GROUP BY content_id, content_text, pos, word
)
SELECT
    content_id,
    content_text AS original_text,
    GROUP_CONCAT(new_word ORDER BY pos SEPARATOR ' ') AS converted_text
FROM FixedWords
GROUP BY content_id, content_text
ORDER BY content_id;
```

### Edge Cases & Review Notes

- Words starting with non-English letters must remain completely unchanged.
- Always include `ORDER BY pos` / `ORDER BY hpos` inside `GROUP_CONCAT` to preserve word and hyphen order.
