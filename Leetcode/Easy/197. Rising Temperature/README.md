---
Difficulty: Easy
Date: 2025-07-29
---

# 197. Rising Temperature

Status: Not started
Difficulty: Easy
Question Link: https://leetcode.com/problems/rising-temperature/
Table: `Weather`

## Solution

### Approach

Self-join `Weather` where `DATEDIFF(w1.recordDate, w2.recordDate) = 1` and compare `w1.temperature > w2.temperature`.
