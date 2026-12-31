---
Difficulty: Easy
Date: 2025-07-29
---

# 1527. Patients With a Condition

## Identifying Patients with Type I Diabetes

## Overview

> [!NOTE]  
> This problem demonstrates pattern matching in SQL to identify medical conditions within a space-delimited string field.

## 1. Problem Description

### 1.1 Table Structure

> [!TIP]  
> The Patients table contains medical records with a conditions field that stores multiple codes separated by spaces.

## Solution

### Approach

The reference SQL query filters and projects the required columns directly from the source table(s).

### Reference SQL Solution

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%' OR conditions LIKE '% DIAB1%';
```

### Edge Cases & Review Notes

- Confirm duplicate rows, `NULL` values, and empty result sets behave as expected.
- Verify output column names match the exact required schema.
