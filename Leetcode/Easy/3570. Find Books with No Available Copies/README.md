---
Difficulty: Easy
Date: 2025-07-29
---

# 3570. Find Books with No Available Copies

## Problem

Find all library books that are currently checked out (`return_date IS NULL`) and have **zero copies available** (`current_borrowers = total_copies`).

**Tables:**
- **`library_books`**: `book_id` (`int`, PK), `title` (`varchar`), `author` (`varchar`), `genre` (`varchar`), `publication_year` (`int`), `total_copies` (`int`)
- **`borrowing_records`**: `record_id` (`int`, PK), `book_id` (`int`), `borrower_name` (`varchar`), `borrow_date` (`date`), `return_date` (`date`)

**Output:**
Return `book_id`, `title`, `author`, `genre`, `publication_year`, and `current_borrowers`, ordered by `current_borrowers DESC`, `title ASC`.

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH CurrentBorrowers AS (
    SELECT
        b.book_id,
        b.title,
        b.author,
        b.genre,
        b.publication_year,
        b.total_copies,
        COUNT(CASE WHEN r.return_date IS NULL THEN 1 END) AS current_borrowers
    FROM
        library_books b
    LEFT JOIN
        borrowing_records r ON b.book_id = r.book_id
    GROUP BY
        b.book_id, b.title, b.author, b.genre, b.publication_year, b.total_copies
)
SELECT
    book_id,
    title,
    author,
    genre,
    publication_year,
    current_borrowers
FROM
    CurrentBorrowers
WHERE
    current_borrowers = total_copies
ORDER BY
    current_borrowers DESC,
    title ASC;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
