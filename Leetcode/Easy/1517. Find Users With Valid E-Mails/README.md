---
Difficulty: Easy
Date: 2025-07-29
---

# 1517. Find Users With Valid E-Mails

## Valid Email Identification Using Regular Expressions

## Overview

> [!NOTE]  
> This problem demonstrates the use of regular expressions in SQL to validate email addresses against specific pattern requirements.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Users table contains user information including their email addresses, some of which may be invalid.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT user_id, name, mail
FROM Users
WHERE SUBSTRING_INDEX(mail, '@', -1) = 'leetcode.com'
AND SUBSTRING_INDEX(mail, '@', 1) REGEXP '^[A-Za-z][A-Za-z0-9_.-]*$';
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
