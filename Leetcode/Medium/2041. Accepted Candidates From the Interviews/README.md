---
Difficulty: Medium
Date: 2025-07-29
---

# 2041. Accepted Candidates From the Interviews

## Problem Understanding

This problem asks us to find candidates who meet two conditions:

1. Have at least two years of experience
2. The sum of their interview scores is strictly greater than 15

Let's build the solution incrementally.

## Step 1: Filter candidates with at least two years of experience

```SQL
SELECT candidate_id
FROM Candidates
WHERE years_of_exp >= 2
```

Explanation: This query identifies all candidates who have at least 2 years of experience, meeting our first condition.

## Step 2: Calculate the total score for each interview

```SQL
SELECT interview_id, SUM(score) AS total_score
FROM Rounds
GROUP BY interview_id
```

Explanation: This query calculates the total score for each interview by summing up the scores from all rounds of that interview.

## Step 3: Join the candidates with their interview scores

```SQL
SELECT c.candidate_id
FROM Candidates c
JOIN (
    SELECT interview_id, SUM(score) AS total_score
    FROM Rounds
    GROUP BY interview_id
) r ON c.interview_id = r.interview_id
WHERE c.years_of_exp >= 2 AND r.total_score > 15
```

Explanation: We join the candidates with the calculated total scores and filter for candidates who meet both conditions - having at least 2 years of experience and a total interview score greater than 15.

## Solution

*Solution coming soon.*
