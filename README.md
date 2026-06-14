# Database Exports for Intelligent Database Query Agent

## Overview

This repository contains CSV exports from two production databases (DB2 and SQL Server) for use with the **Intelligent Database Query Agent**. The agent allows users to query archived database data using natural language without requiring a live database connection.

**Export Date:** March 15, 2024  
**Version:** 1.0

---

## Directory Structure

```
database_exports/
├── db2_exports/              # DB2 database exports (10 tables)
│   ├── customers.csv
│   ├── products.csv
│   ├── sales.csv
│   ├── inventory.csv
│   ├── suppliers.csv
│   ├── employees.csv
│   ├── warehouses.csv
│   ├── purchase_orders.csv
│   ├── shipments.csv
│   └── returns.csv
├── sqlserver_exports/        # SQL Server database exports (10 tables)
│   ├── orders.csv
│   ├── order_items.csv
│   ├── payments.csv
│   ├── invoices.csv
│   ├── customer_reviews.csv
│   ├── promotions.csv
│   ├── support_tickets.csv
│   ├── shipping_carriers.csv
│   └── product_categories.csv
├── metadata.json             # Schema and metadata information
└── README.md                 # This file
```

---

## Database Information

### 1. DB2 Production Database

**Database Name:** `db2_production`  
**Database Type:** IBM DB2  
**Total Tables:** 10  
**Total Records:** ~200+

#### Tables Overview

| Table Name | Records | Description |
|------------|---------|-------------|
| customers | 15 | Customer master data with segments and credit limits |
| products | 20 | Product catalog with pricing and inventory details |
| sales | 25 | Sales transactions with payment and delivery info |
| inventory | 20 | Inventory levels across warehouses |
| suppliers | 10 | Supplier contact and payment information |
| employees | 16 | Employee records with department and salary |
| warehouses | 8 | Warehouse locations and capacity |
| purchase_orders | 20 | Purchase orders to suppliers |
| shipments | 25 | Shipment tracking and delivery status |
| returns | 10 | Product returns and refund information |

#### Key Relationships

- `sales.customer_id` → `customers.customer_id`
- `sales.product_id` → `products.product_id`
- `sales.sales_rep_id` → `employees.employee_id`
- `inventory.product_id` → `products.product_id`
- `inventory.warehouse_id` → `warehouses.warehouse_id`
- `products.supplier_id` → `suppliers.supplier_id`
- `shipments.sale_id` → `sales.sale_id`
- `returns.sale_id` → `sales.sale_id`

---

### 2. SQL Server Production Database

**Database Name:** `sqlserver_production`  
**Database Type:** Microsoft SQL Server  
**Total Tables:** 10  
**Total Records:** ~180+

#### Tables Overview

| Table Name | Records | Description |
|------------|---------|-------------|
| orders | 25 | Customer orders with status and payment method |
| order_items | 46 | Line items for each order |
| payments | 25 | Payment transactions with gateway details |
| invoices | 25 | Customer invoices with payment status |
| customer_reviews | 15 | Product reviews and ratings |
| promotions | 10 | Promotional campaigns and discount codes |
| support_tickets | 15 | Customer support tickets and resolutions |
| shipping_carriers | 5 | Shipping carrier information and rates |
| product_categories | 15 | Product category hierarchy |

#### Key Relationships

- `order_items.order_id` → `orders.order_id`
- `payments.order_id` → `orders.order_id`
- `invoices.order_id` → `orders.order_id`
- `customer_reviews.order_id` → `orders.order_id`
- `support_tickets.order_id` → `orders.order_id`
- `product_categories.parent_category_id` → `product_categories.category_id`

---

## Sample Queries

### DB2 Database Queries

#### 1. Get Premium Customers
```sql
SELECT customer_id, first_name, last_name, email, credit_limit
FROM customers
WHERE customer_segment = 'Premium'
ORDER BY credit_limit DESC;
```

#### 2. Top Products by Revenue
```sql
SELECT p.product_name, p.category, SUM(s.total_amount) as total_revenue
FROM sales s
JOIN products p ON s.product_id = p.product_id
GROUP BY p.product_id, p.product_name, p.category
ORDER BY total_revenue DESC
LIMIT 10;
```

#### 3. Low Stock Alert
```sql
SELECT p.product_name, i.warehouse_id, i.quantity_available, i.reorder_point
FROM inventory i
JOIN products p ON i.product_id = p.product_id
WHERE i.quantity_available < i.reorder_point
ORDER BY i.quantity_available ASC;
```

#### 4. Sales by Employee
```sql
SELECT e.first_name, e.last_name, e.job_title, 
       COUNT(s.sale_id) as total_sales,
       SUM(s.total_amount) as total_revenue
FROM employees e
JOIN sales s ON e.employee_id = s.sales_rep_id
GROUP BY e.employee_id, e.first_name, e.last_name, e.job_title
ORDER BY total_revenue DESC;
```

#### 5. Monthly Sales Trend
```sql
SELECT 
    EXTRACT(YEAR FROM sale_date) as year,
    EXTRACT(MONTH FROM sale_date) as month,
    COUNT(*) as order_count,
    SUM(total_amount) as monthly_revenue
FROM sales
GROUP BY EXTRACT(YEAR FROM sale_date), EXTRACT(MONTH FROM sale_date)
ORDER BY year, month;
```

---

### SQL Server Database Queries

#### 1. Completed Orders in 2024
```sql
SELECT order_id, customer_id, order_date, total_amount, payment_method
FROM orders
WHERE order_status = 'Completed' 
  AND order_date >= '2024-01-01'
ORDER BY order_date DESC;
```

#### 2. Order Details with Items
```sql
SELECT o.order_id, o.order_date, o.total_amount,
       oi.product_id, oi.quantity, oi.unit_price, oi.line_total
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_id = 'ORD1001';
```

#### 3. Product Ratings Analysis
```sql
SELECT product_id, 
       AVG(rating) as average_rating,
       COUNT(*) as review_count,
       SUM(CASE WHEN rating >= 4 THEN 1 ELSE 0 END) as positive_reviews
FROM customer_reviews
GROUP BY product_id
ORDER BY average_rating DESC;
```

#### 4. Active Promotions
```sql
SELECT promotion_code, promotion_name, discount_type, discount_value,
       start_date, end_date, times_used, usage_limit
FROM promotions
WHERE active_status = 'Active'
  AND GETDATE() BETWEEN start_date AND end_date
ORDER BY discount_value DESC;
```

#### 5. Support Ticket Summary
```sql
SELECT category, ticket_status, priority,
       COUNT(*) as ticket_count,
       AVG(satisfaction_rating) as avg_satisfaction
FROM support_tickets
GROUP BY category, ticket_status, priority
ORDER BY ticket_count DESC;
```

#### 6. Payment Gateway Analysis
```sql
SELECT payment_gateway, payment_method,
       COUNT(*) as transaction_count,
       SUM(payment_amount) as total_amount,
       SUM(processing_fee) as total_fees
FROM payments
WHERE payment_status = 'Completed'
GROUP BY payment_gateway, payment_method
ORDER BY total_amount DESC;
```

---

## Using with Intelligent Database Query Agent

### Setup Instructions

1. **Clone or Download Repository**
   ```bash
   git clone <repository-url>
   cd database_exports
   ```

2. **Configure Agent**
   - Point the agent to the `database_exports` directory
   - Load `metadata.json` for schema information
   - Configure database mappings in agent settings

3. **Sample Agent Prompts**

   **Example 1: Natural Language Query**
   ```
   User: "Show me all premium customers from the DB2 database"
   
   Agent Response:
   - Database: db2_production
   - Table: customers
   - Query: SELECT * FROM customers WHERE customer_segment = 'Premium'
   - Results: [15 rows displayed]
   ```

   **Example 2: Aggregation Query**
   ```
   User: "What's the total revenue by product category in SQL Server?"
   
   Agent Response:
   - Database: sqlserver_production
   - Tables: orders, order_items
   - Query: SELECT ... GROUP BY category
   - Results: [Aggregated data with charts]
   ```

   **Example 3: Join Query**
   ```
   User: "List all sales with customer names from DB2 in January 2024"
   
   Agent Response:
   - Database: db2_production
   - Tables: sales, customers
   - Query: SELECT c.first_name, c.last_name, s.* 
            FROM sales s JOIN customers c ...
   - Results: [Combined data from both tables]
   ```

---

## Data Dictionary

### Common Data Types

- **VARCHAR(n)**: Variable-length string
- **INTEGER**: Whole numbers
- **DECIMAL(p,s)**: Decimal numbers with precision
- **DATE**: Date values (YYYY-MM-DD)
- **CHAR(n)**: Fixed-length string

### Common Field Patterns

- **_id fields**: Primary or foreign keys
- **_date fields**: Date/timestamp values
- **_amount fields**: Monetary values (DECIMAL)
- **_status fields**: Status indicators (VARCHAR)
- **_pct fields**: Percentage values (DECIMAL)

---

## Data Quality Notes

### DB2 Database
- All customer emails are unique
- Product IDs follow pattern: P1001-P1020
- Sales dates range: January 2024 - March 2024
- All monetary values in USD
- Employee IDs follow pattern: R001-R016

### SQL Server Database
- Order IDs follow pattern: ORD1001-ORD1025
- Payment transaction IDs are unique
- Invoice numbers follow pattern: INV-2024-001
- Review ratings: 1-5 scale
- All dates in ISO format (YYYY-MM-DD)

---

## Maintenance and Updates

### Last Export Details
- **DB2 Database**: Exported on 2024-03-15
- **SQL Server Database**: Exported on 2024-03-15
- **Export Method**: Full table export to CSV
- **Character Encoding**: UTF-8
- **Delimiter**: Comma (,)
- **Quote Character**: Double quotes (")

### Update Schedule
- Quarterly exports recommended
- Incremental exports for large tables
- Archive old exports after 1 year

---

## Troubleshooting

### Common Issues

1. **CSV Parsing Errors**
   - Ensure UTF-8 encoding
   - Check for special characters in data
   - Verify delimiter consistency

2. **Missing Data**
   - Check foreign key relationships
   - Verify export completeness
   - Review metadata.json for table info

3. **Query Performance**
   - Use indexed columns (IDs) in WHERE clauses
   - Limit result sets for large tables
   - Consider caching frequently accessed data

---

## Security and Compliance

- **Data Sensitivity**: Contains PII (customer names, emails, addresses)
- **Access Control**: Restrict access to authorized users only
- **Data Retention**: Follow company data retention policies
- **Compliance**: GDPR/CCPA considerations for customer data

---

## Support and Contact

For questions or issues with the database exports:

- **Technical Support**: support@company.com
- **Data Team**: data-team@company.com
- **Documentation**: [Internal Wiki Link]

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-03-15 | Initial export with 20 tables |

---

## License

Internal use only. Do not distribute outside the organization.

---

**Generated by:** Database Export Automation Tool  
**Last Updated:** 2024-03-15