---
Difficulty: Easy
Date: 2025-07-29
---

# 1148. Article Views I

## Problem

Find all authors who have viewed **at least one of their own articles** (`author_id = viewer_id`).

**Table:**
- **`Views`**: `article_id` (`int`), `author_id` (`int`), `viewer_id` (`int`), `view_date` (`date`)

**Output:**
Return distinct `id` (the `author_id`), ordered by `id ASC`.

## Solution

### Approach

Filter rows where `author_id = viewer_id`, take `DISTINCT author_id AS id`, and sort ascending.

### Reference SQL Solution

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id ASC;
```
