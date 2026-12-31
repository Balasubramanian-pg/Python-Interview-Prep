---
Difficulty: Easy
Date: 2025-07-29
---

# 3150. Invalid Tweets II

## Invalid Tweets Identification (Multiple Criteria)

## Overview

> [!NOTE]  
> This problem demonstrates advanced filtering with multiple conditions, including character length and pattern counting in SQL.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Tweets table contains social media posts that need validation against multiple business rules.

## Solution

### Approach

The reference SQL query solves this problem using `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT tweet_id
FROM Tweets
WHERE 
    -- Criterion 1: Length exceeds 140 characters
    CHAR_LENGTH(content) > 140
    
    -- Criterion 2: More than 3 mentions (@)
    OR (CHAR_LENGTH(content) - CHAR_LENGTH(REPLACE(content, '@', ''))) > 3
    
    -- Criterion 3: More than 3 hashtags (#)
    OR (CHAR_LENGTH(content) - CHAR_LENGTH(REPLACE(content, '#', ''))) > 3
    
ORDER BY tweet_id;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
