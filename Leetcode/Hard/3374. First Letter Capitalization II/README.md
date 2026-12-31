---
Difficulty: Hard
Date: 2025-07-29
---

# 3374. First Letter Capitalization II

## Problem

Transform each word (maximal non-space sequence) in `content_text`:
- If it starts with a non-English letter, leave it unchanged.
- If it consists of English-letter parts joined by hyphens (`-`), capitalize the first letter of each part and lowercase the rest (e.g., `QUICK-brown` → `Quick-Brown`).
- Otherwise, capitalize the first letter and lowercase the remaining English letters (keeping special characters unchanged).

**Table:**
- **`user_content`**: `content_id` (`int`, PK), `content_text` (`varchar`)

**Output:**
Return `content_id`, `original_text`, and `converted_text`.

## Solution

### Approach

Split `content_text` into words using a recursive CTE, transform each word (skipping words starting with non-letters, capitalizing each hyphen-delimited part otherwise), and reassemble with `GROUP_CONCAT`.
