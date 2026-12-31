---
Difficulty: Hard
Date: 2025-07-29
---

# 3451. Find Invalid IP Addresses

## Problem

Find all **invalid IPv4 addresses** in the server access logs and count their occurrences. An IPv4 address is invalid if it:
- Has fewer or more than **4 octets**
- Contains any octet **> 255**
- Has **leading zeros** in any octet (e.g., `01.02.03.04`)

**Table:**
- **`logs`**: `log_id` (`int`, PK), `ip` (`varchar`), `status_code` (`int`)

**Output:**
Return `ip` and `invalid_count`, ordered by `invalid_count DESC`, `ip DESC`.

## Solution

### Approach

Validate each `ip` using a strict IPv4 pattern (4 dot-separated octets, no leading zeros, each octet `0–255`), filter to invalid IPs, count, and order descending.

### Reference SQL Solution

```sql
SELECT
    ip,
    COUNT(*) AS invalid_count
FROM logs
WHERE ip NOT REGEXP '^(0|[1-9][0-9]?|1[0-9]{2}|2[0-4][0-9]|25[0-5])(\.(0|[1-9][0-9]?|1[0-9]{2}|2[0-4][0-9]|25[0-5])){3}$'
GROUP BY ip
ORDER BY invalid_count DESC, ip DESC;
```

### Edge Cases & Review Notes

- Regex explicitly rejects leading zeros (like `01`), octets `> 255`, and addresses with fewer or more than 4 octets.
- Sort both `invalid_count` and `ip` in descending order.
