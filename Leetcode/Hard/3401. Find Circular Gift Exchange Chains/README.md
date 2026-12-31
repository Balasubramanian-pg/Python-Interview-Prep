---
Difficulty: Hard
Date: 2025-07-29
---

# 3401. Find Circular Gift Exchange Chains

Status: Not started
Difficulty: Hard
Category: Recrusive CTE
Sub Category:
  - Join
Question Link: https://leetcode.com/problems/find-circular-gift-exchange-chains
**Description**

Table: `SecretSanta`

## Solution

### Approach

The reference SQL query solves this problem using a CTE (`WITH` clause) to stage intermediate results, window functions for ranking or row-to-row comparisons, table joins to combine related entities, `GROUP BY` aggregation, `UNION` to combine result sets, `DISTINCT` to eliminate duplicates, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
WITH RECURSIVE chain_tracking AS (
    -- Start with each employee
    SELECT
        giver_id AS start_id,
        giver_id AS current_id,
        receiver_id AS next_id,
        gift_value,
        1 AS chain_length,
        gift_value AS total_value,
        CONCAT(',', giver_id, ',') AS chain_members  -- Include delimiters for easier search
    FROM
        SecretSanta

    UNION ALL

    -- Follow the chain
    SELECT
        ct.start_id,
        ss.giver_id AS current_id,
        ss.receiver_id AS next_id,
        ss.gift_value,
        ct.chain_length + 1,
        ct.total_value + ss.gift_value,
        CONCAT(ct.chain_members, ss.giver_id, ',')  -- Keep building the chain
    FROM
        chain_tracking ct
    JOIN
        SecretSanta ss ON ct.next_id = ss.giver_id
    WHERE
        -- Stop when we reach the starting employee again (completing the cycle)
        ss.giver_id != ct.start_id AND
        -- Avoid visiting any employee twice
        LOCATE(CONCAT(',', ss.giver_id, ','), ct.chain_members) = 0 AND
        -- Avoid infinite loops
        ct.chain_length < (SELECT COUNT(*) FROM SecretSanta)
),
complete_chains AS (
    -- Add one more step to complete the cycle
    SELECT
        ct.chain_members AS chain_signature,  -- Use this to identify unique chains
        ct.chain_length + 1 AS chain_length,
        ct.total_value + ss.gift_value AS total_value
    FROM
        chain_tracking ct
    JOIN
        SecretSanta ss ON ct.next_id = ss.giver_id
    WHERE
        ss.giver_id = ct.start_id AND  -- The cycle is complete when we get back to the start
        ct.chain_length > 1            -- Ensure it's a non-trivial cycle
),
-- Get distinct chains
unique_chains AS (
    SELECT DISTINCT
        chain_signature,
        chain_length,
        total_value
    FROM
        complete_chains
)
-- Assign chain IDs based on the order specified
SELECT
    ROW_NUMBER() OVER (ORDER BY chain_length DESC, total_value DESC) AS chain_id,
    chain_length,
    total_value AS total_gift_value
FROM (
    -- Since the same chain might be detected multiple times (starting from different employees),
    -- we need to deduplicate based on chain characteristics
    SELECT
        chain_length,
        total_value
    FROM
        unique_chains
    GROUP BY
        chain_length, total_value
) AS deduplicated_chains
ORDER BY
    chain_length DESC, total_value DESC;
```

### Edge Cases & Review Notes

- Double-check tie handling (`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`).
- Confirm tie-breaker sort columns and directions match the specification.
