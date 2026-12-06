
# Illustrative Governed Data Query

This example demonstrates how a conversational enterprise data assistant might handle a database question while considering query validation and sensitive information protection.

All schemas, policies, and data are fictional.

## Example Database Schema

Table: `sample_orders`

| Column | Description | Classification |
|---|---|---|
| order_id | Order identifier | General |
| customer_id | Customer identifier | Sensitive |
| order_date | Date of order | General |
| order_status | Order status | General |
| order_amount | Order amount | General |

## Example User Request

"Show the number of orders grouped by order status."

## Illustrative SQL

```sql
SELECT
    order_status,
    COUNT(*) AS total_orders
FROM sample_orders
GROUP BY order_status;
```

## Illustrative Validation Considerations

- Check SQL syntax.
- Review the tables and columns referenced.
- Consider applicable access policies.
- Avoid unnecessary exposure of sensitive fields.

## Example Response Structure

| Order Status | Total Orders |
|---|---:|
| Completed | 120 |
| Pending | 35 |
| Cancelled | 12 |

*All values are fictional and are not production results.*

## Purpose

This example demonstrates the relationship between conversational data access, SQL validation, and governance considerations.

It is an illustrative example, not a reproduction of the original application.
