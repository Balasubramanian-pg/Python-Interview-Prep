---
Difficulty: Easy
Date: 2025-07-29
---

# 1683. Invalid Tweets

## Identifying Invalid Tweets (Character Length Validation)

## Overview

> [!NOTE]  
> This problem demonstrates how to filter records based on string length criteria in SQL, a common requirement for content validation.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Tweets table contains tweet metadata with content that must be validated for length.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
