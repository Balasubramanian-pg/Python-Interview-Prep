# 597. Friend Requests I

Status: Not started
Difficulty: Easy
Category: Subquery
Sub Category:
  - DISTINCT
  - IFNULL()
Question Link: https://leetcode.com/problems/friend-requests-i-overall-acceptance-rate
**Description**

Table: `FriendRequest`

## Solution

### Approach

The reference SQL query solves this problem using `DISTINCT` to eliminate duplicates.

### Reference SQL Solution

```sql
SELECT
    IF(req.cnt = 0, 0.00, ROUND(acc.cnt / req.cnt, 2)) AS accept_rate
FROM
    (SELECT COUNT(DISTINCT sender_id, send_to_id) AS cnt FROM FriendRequest) AS req,
    (SELECT COUNT(DISTINCT requester_id, accepter_id) AS cnt FROM RequestAccepted) AS acc;
```

### Edge Cases & Review Notes

- Use `COUNT(DISTINCT ...)` carefully when source tables can contain duplicate rows.
- Check rounding precision and guard against division by zero on empty groups.
