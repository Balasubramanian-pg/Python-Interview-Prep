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

*Solution coming soon.*
