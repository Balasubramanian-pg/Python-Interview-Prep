---
Difficulty: Easy
Date: 2025-07-29
---

# 3436. Find Valid Emails

## Valid Email Identification Using Regular Expressions

## Overview

> [!NOTE]  
> This problem demonstrates advanced email validation using regular expressions in SQL, enforcing multiple business rules for valid email formats.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Users table contains email addresses that need validation against specific format requirements.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT user_id, email
FROM Users
WHERE 
    CHAR_LENGTH(email) - CHAR_LENGTH(REPLACE(email, '@', '')) = 1
    AND RIGHT(email, 4) = '.com'
    AND SUBSTRING_INDEX(email, '@', 1) REGEXP '^[A-Za-z0-9_]+$'
    AND SUBSTRING_INDEX(SUBSTRING_INDEX(email, '@', -1), '.', 1) REGEXP '^[A-Za-z]+$';
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
