---
Difficulty: Hard
Date: 2025-07-29
---

# 2118. Build the Equation

## Problem Understanding

In plain English, we need to:

1. Create an equation string from terms in a table
2. Each term has a power and a factor
3. Format each term as "+factorX^power" or "-factorX^power" (using absolute value of factor)
4. Special cases: if power=1, omit "^power"; if power=0, omit "X^power"
5. Terms must be in descending order of power
6. The equation ends with "=0"

Let's build the solution incrementally:

## Step 1: Format terms based on their power and factor

```SQL
SELECT
    power,
    CASE
        WHEN factor > 0 THEN CONCAT('+', factor)
        WHEN factor < 0 THEN CONCAT('-', ABS(factor))
    END AS term_sign_and_factor
FROM Terms
ORDER BY power DESC;
```

Explanation: We start by creating the sign and factor part of each term. If the factor is positive, we add a '+' before it; if negative, we add a '-' and use the absolute value of the factor.

## Step 2: Add the 'X' and power notation to each term

```SQL
SELECT
    power,
    CASE
        WHEN power = 0 THEN CASE
                               WHEN factor > 0 THEN CONCAT('+', factor)
                               WHEN factor < 0 THEN CONCAT('-', ABS(factor))
                           END
        WHEN power = 1 THEN CASE
                               WHEN factor > 0 THEN CONCAT('+', factor, 'X')
                               WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X')
                           END
        ELSE CASE
                WHEN factor > 0 THEN CONCAT('+', factor, 'X^', power)
                WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X^', power)
             END
    END AS formatted_term
FROM Terms
ORDER BY power DESC;
```

Explanation: Now we add the variable 'X' and power notation based on the special cases:

- For power=0: just use the sign and factor (no X or power)
- For power=1: add X but no power
- For all other powers: include X^power

## Step 3: Concatenate all terms into the equation

```SQL
SELECT CONCAT(
        GROUP_CONCAT(
            CASE
                WHEN power = 0 THEN CASE
                                      WHEN factor > 0 THEN CONCAT('+', factor)
                                      WHEN factor < 0 THEN CONCAT('-', ABS(factor))
                                   END
                WHEN power = 1 THEN CASE
                                      WHEN factor > 0 THEN CONCAT('+', factor, 'X')
                                      WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X')
                                   END
                ELSE CASE
                        WHEN factor > 0 THEN CONCAT('+', factor, 'X^', power)
                        WHEN factor < 0 THEN CONCAT('-', ABS(factor), 'X^', power)
                     END
            END
            ORDER BY power DESC SEPARATOR ''
        ), '=0'
    ) AS equation
FROM Terms;
```

Explanation: We use GROUP_CONCAT to combine all the formatted terms into a single string, ordered by power in descending order. Then we append "=0" to complete the equation.

## Solution

*Solution coming soon.*
