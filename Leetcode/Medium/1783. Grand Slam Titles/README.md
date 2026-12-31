---
Difficulty: Medium
Date: 2025-07-29
---

# 1783. Grand Slam Titles

## Problem

Find the total number of Grand Slam tennis tournaments won by each player who has won **at least one** tournament.

**Tables:**

- **`Players`**: `player_id` (`int`, PK), `player_name` (`varchar`)
- **`Championships`**: `year` (`int`, PK), `Wimbledon` (`int`), `Fr_open` (`int`), `US_open` (`int`), `Au_open` (`int`) — each column holds the winning `player_id`

**Output:**
Return `player_id`, `player_name`, and `grand_slams_count` in any order.

## Solution

### Approach

Unpivot the four tournament winner columns with `UNION ALL`, join to `Players`, and count wins per player.
