---
Difficulty: Easy
Date: 2025-07-29
---

# 1809. Ad-Free Sessions

## Problem Summary

We need to find all session IDs where no ads were shown to the customer during the session. A session has a start time and end time, and we need to check if any ads were shown to the customer within that time interval.

Let's build the solution incrementally:

### Step 1: Identify sessions where ads were shown

```SQL
SELECT DISTINCT p.session_id
FROM Playback p
JOIN Ads a ON p.customer_id = a.customer_id
WHERE a.timestamp BETWEEN p.start_time AND p.end_time;
```

Explanation: This query joins the Playback and Ads tables on customer_id and filters for cases where the ad timestamp falls within the session's time range. The result is a list of sessions where at least one ad was shown.

### Step 2: Find sessions with no ads using NOT IN

```SQL
SELECT session_id
FROM Playback
WHERE session_id NOT IN (
    SELECT DISTINCT p.session_id
    FROM Playback p
    JOIN Ads a ON p.customer_id = a.customer_id
    WHERE a.timestamp BETWEEN p.start_time AND p.end_time
);
```

Explanation: Now we use NOT IN to find all sessions that aren't in the list of sessions with ads. These are the sessions where no ads were shown.

### Step 3: Alternative approach using LEFT JOIN and NULL check

```SQL
SELECT p.session_id
FROM Playback p
LEFT JOIN Ads a ON p.customer_id = a.customer_id
    AND a.timestamp BETWEEN p.start_time AND p.end_time
WHERE a.ad_id IS NULL;
```

Explanation: This alternative approach uses a LEFT JOIN to include all sessions, then filters for cases where no matching ad was found (indicated by a.ad_id IS NULL). This is often more efficient than using NOT IN.

## Solution

*Solution coming soon.*
