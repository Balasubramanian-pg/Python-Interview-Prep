---
Difficulty: Medium
Date: 2025-07-29
---

# 3475. DNA Pattern Recognition

## Problem Statement

Biologists are studying basic patterns in DNA sequences. The goal is to identify `sample_id`s with the following patterns:

1. Sequences that start with `ATG` (a common start codon).
2. Sequences that end with either `TAA`, `TAG`, or `TGA` (stop codons).
3. Sequences containing the motif `ATAT` (a simple repeated pattern).
4. Sequences that have at least 3 consecutive `G`s (like `GGG` or `GGGG`).

The result should be a table ordered by `sample_id` in ascending order.

## Example

### Input

**Samples Table:**

| sample_id | dna_sequence     | species   |
|-----------|------------------|-----------|
| 1         | ATGCTAGCTAGCTAA  | Human     |
| 2         | GGGTCAATCATC     | Human     |
| 3         | ATATATCGTAGCTA   | Human     |
| 4         | ATGGGGTCATCATAA  | Mouse     |
| 5         | TCAGTCAGTCAG     | Mouse     |
| 6         | ATATCGCGCTAG     | Zebrafish |
| 7         | CGTATGCGTCGTA    | Zebrafish |

### Output

| sample_id | dna_sequence     | species   | has_start | has_stop | has_atat | has_ggg |
|-----------|------------------|-----------|-----------|----------|----------|---------|
| 1         | ATGCTAGCTAGCTAA  | Human     | 1         | 1        | 0        | 0       |
| 2         | GGGTCAATCATC     | Human     | 0         | 0        | 0        | 1       |
| 3         | ATATATCGTAGCTA   | Human     | 0         | 0        | 1        | 0       |
| 4         | ATGGGGTCATCATAA  | Mouse     | 1         | 1        | 0        | 1       |
| 5         | TCAGTCAGTCAG     | Mouse     | 0         | 0        | 0        | 0       |
| 6         | ATATCGCGCTAG     | Zebrafish | 0         | 1        | 1        | 0       |
| 7         | CGTATGCGTCGTA    | Zebrafish | 0         | 0        | 0        | 0       |

## Solution

### Approach

The reference SQL query solves this problem using `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    sample_id,
    dna_sequence,
    species,
    CASE
        WHEN dna_sequence LIKE 'ATG%' THEN 1
        ELSE 0
    END AS has_start,
    CASE
        WHEN dna_sequence LIKE '%TAA' OR dna_sequence LIKE '%TAG' OR dna_sequence LIKE '%TGA' THEN 1
        ELSE 0
    END AS has_stop,
    CASE
        WHEN dna_sequence LIKE '%ATAT%' THEN 1
        ELSE 0
    END AS has_atat,
    CASE
        WHEN dna_sequence LIKE '%GGG%' OR dna_sequence LIKE '%GGGG%' THEN 1
        ELSE 0
    END AS has_ggg
FROM
    Samples
ORDER BY
    sample_id ASC;
```

### Edge Cases & Review Notes

- Confirm tie-breaker sort columns and directions match the specification.
