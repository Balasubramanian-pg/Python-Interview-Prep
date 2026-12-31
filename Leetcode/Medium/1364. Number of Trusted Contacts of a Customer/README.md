---
Difficulty: Medium
Date: 2025-07-29
---

# 1364. Number of Trusted Contacts of a Customer

## Problem Summary

We need to query data from three tables (Customers, Contacts, and Invoices) to return the following for each invoice:

1. Customer name
2. Price
3. Total count of contacts for the customer
4. Count of trusted contacts (contacts who are also customers)

The result should be ordered by invoice_id.

## Data Analysis

Let's understand the relationships between the tables:

- **Invoices**: Contains invoice information with user_id linking to customers
- **Customers**: Contains customer information
- **Contacts**: Contains contact information for each customer (user_id)

A trusted contact is someone who:

1. Is a contact of the customer (exists in Contacts table)
2. Is also a customer (their email exists in Customers table)

## Solution

### Approach

The reference SQL query solves this problem using outer joins to preserve unmatched rows, `GROUP BY` aggregation, `CASE WHEN` conditional logic, `ORDER BY` to match required output ordering.

### Reference SQL Solution

```sql
SELECT
    i.invoice_id,
    c.customer_name,
    i.price,
    COUNT(ct.contact_email) AS contacts_cnt,
    SUM(
        CASE WHEN EXISTS (
            SELECT 1 FROM Customers c2
            WHERE c2.email = ct.contact_email
        ) THEN 1 ELSE 0 END
    ) AS trusted_contacts_cnt
FROM
    Invoices i
    JOIN Customers c ON i.user_id = c.customer_id
    LEFT JOIN Contacts ct ON i.user_id = ct.user_id
GROUP BY
    i.invoice_id, c.customer_name, i.price
ORDER BY
    i.invoice_id;
```

### Edge Cases & Review Notes

- Verify `NULL` handling and `COALESCE`/`IFNULL` defaults for unmatched rows.
- Confirm tie-breaker sort columns and directions match the specification.
