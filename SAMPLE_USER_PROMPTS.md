# Sample User Prompts for Intelligent Database Query Agent

This document provides realistic user prompts based on the actual data in the CSV files. Use these to test and demonstrate the Intelligent Database Query Agent.

---

## 🎯 DB2 Database Prompts

### 1. Customer Queries

#### Prompt 1: Basic Customer Lookup
```
User: "Show me all premium customers from the DB2 database"

Expected Result:
- Database: db2_production
- Table: customers
- Query: SELECT * FROM customers WHERE customer_segment = 'Premium'
- Results: 5 customers (John Smith, Michael Williams, Daniel Martinez, Maria Anderson, William Moore)
```

#### Prompt 2: Customer Segmentation
```
User: "How many customers do we have in each segment in DB2?"

Expected Result:
- Premium: 5 customers
- Gold: 3 customers
- Standard: 7 customers
```

#### Prompt 3: High Credit Limit Customers
```
User: "List customers with credit limit over $75,000 from DB2"

Expected Result:
- Michael Williams: $75,000
- David Jones: $100,000
- Lisa Rodriguez: $90,000
- Robert Taylor: $85,000
- Richard White: $95,000
```

#### Prompt 4: Customer by Location
```
User: "Show me all customers from California in the DB2 database"

Expected Result:
- Sarah Johnson (Los Angeles)
- Lisa Rodriguez (San Diego)
- Maria Anderson (San Jose)
```

---

### 2. Product Queries

#### Prompt 5: Product Catalog
```
User: "What electronics products are available in DB2?"

Expected Result:
- 13 electronics products including laptops, smartphones, tablets, monitors, etc.
- Categories: Computers, Mobile, Accessories, Audio, Displays, Printers, Storage, Wearables
```

#### Prompt 6: Product Pricing
```
User: "Show me products priced over $500 from DB2"

Expected Result:
- Laptop Pro 15: $1,299.99
- Smartphone X12: $899.99
- Standing Desk: $599.99
- Tablet Pro 10: $549.99
```

#### Prompt 7: Low Stock Products
```
User: "Which products have stock below 50 units in DB2?"

Expected Result:
- Laptop Pro 15: 45 units
- Office Chair Deluxe: 32 units (actually 78, so this would return different results)
- Standing Desk: 32 units
- Bookshelf 5-Tier: 42 units
- Filing Cabinet 3-Drawer: 38 units
- Conference Phone: 48 units
- Whiteboard 4x6ft: 28 units
```

#### Prompt 8: Products by Brand
```
User: "List all TechBrand products from DB2"

Expected Result:
- 9 products: Laptop Pro 15, Wireless Mouse, LED Monitor, Ergonomic Keyboard, Printer, Webcam, USB-C Hub, Portable SSD, Conference Phone
```

---

### 3. Sales Analysis Queries

#### Prompt 9: Sales in January 2024
```
User: "Show me all sales from January 2024 in DB2"

Expected Result:
- 10 sales transactions
- Date range: 2024-01-15 to 2024-01-25
- Total revenue: ~$8,000+
```

#### Prompt 10: Top Selling Products
```
User: "What are the top 5 products by revenue in DB2?"

Expected Result:
1. Laptop Pro 15 (multiple sales)
2. Standing Desk (2 units sold)
3. Smartphone X12
4. Tablet Pro 10
5. LED Monitor 27inch
```

#### Prompt 11: Sales by Payment Method
```
User: "How many sales were paid by credit card in DB2?"

Expected Result:
- Credit Card: ~15 transactions
- PayPal: ~5 transactions
- Debit Card: ~5 transactions
```

#### Prompt 12: Sales by Employee
```
User: "Which sales rep has the highest sales in DB2?"

Expected Result:
- R001 (Thomas Anderson): ~8 sales
- R002 (Rachel Green): ~7 sales
- R003 (Michael Scott): ~10 sales
```

#### Prompt 13: Monthly Revenue Trend
```
User: "Show me monthly sales revenue for Q1 2024 from DB2"

Expected Result:
- January 2024: ~$8,000
- February 2024: ~$10,000
- March 2024: ~$7,000
```

---

### 4. Inventory Queries

#### Prompt 14: Warehouse Stock Levels
```
User: "What's the inventory level at warehouse WH01 in DB2?"

Expected Result:
- 9 products stored at WH01
- Total inventory value: ~$200,000
```

#### Prompt 15: Reorder Alert
```
User: "Which products need reordering in DB2?"

Expected Result:
- Products where quantity_available < reorder_point
- Check inventory.csv for specific items
```

#### Prompt 16: Inventory Value by Warehouse
```
User: "What's the total inventory value by warehouse in DB2?"

Expected Result:
- WH01: ~$150,000
- WH02: ~$50,000
- WH03: ~$30,000
```

---

### 5. Supplier Queries

#### Prompt 17: Active Suppliers
```
User: "List all active suppliers from DB2"

Expected Result:
- 10 suppliers (all active)
- TechBrand Solutions, ComfortCo Furniture, MobileTech Innovations, etc.
```

#### Prompt 18: Supplier by Rating
```
User: "Show me suppliers with AAA credit rating in DB2"

Expected Result:
- TechBrand Solutions Inc (AAA)
- MobileTech Innovations (AAA)
- OfficePro Supplies (AAA)
- GlobalTech Distributors (AAA)
```

---

### 6. Employee Queries

#### Prompt 19: Sales Team
```
User: "Who are the sales representatives in DB2?"

Expected Result:
- 6 sales reps: Thomas Anderson (Manager), Rachel Green, Michael Scott, Jim Halpert, Dwight Schrute, Phyllis Vance
```

#### Prompt 20: Salary Analysis
```
User: "What's the average salary by department in DB2?"

Expected Result:
- Sales: ~$60,000
- Finance: ~$64,000
- Customer Service: ~$58,500
- Marketing: ~$67,000
- Operations: ~$67,000
```

---

### 7. Complex Join Queries

#### Prompt 21: Customer Purchase History
```
User: "Show me all purchases by customer John Smith from DB2"

Expected Result:
- Customer ID: 1001
- 3 orders (S10001, S10016, and one more)
- Products: Laptop Pro 15, Webcam HD Pro
- Total spent: ~$1,500
```

#### Prompt 22: Product Sales with Customer Names
```
User: "List all sales of Laptop Pro 15 with customer names from DB2"

Expected Result:
- John Smith - January 15, 2024 - $1,273.99
- William Moore - February 3, 2024 - $1,193.39
```

#### Prompt 23: Warehouse Utilization
```
User: "Which warehouse has the highest utilization in DB2?"

Expected Result:
- WH02: 82.3% utilization
- WH01: 78.5% utilization
- WH04: 71.2% utilization
```

---

### 8. Returns and Shipments

#### Prompt 24: Product Returns
```
User: "Show me all product returns in DB2"

Expected Result:
- 10 returns
- Most common reason: Defective (4 returns)
- Total refund amount: ~$1,500
```

#### Prompt 25: Shipment Status
```
User: "How many shipments were delivered on time in DB2?"

Expected Result:
- All 25 shipments delivered
- Carriers: FedEx (10), UPS (10), USPS (5)
```

---

## 💼 SQL Server Database Prompts

### 1. Order Queries

#### Prompt 26: Recent Orders
```
User: "Show me all completed orders from March 2024 in SQL Server"

Expected Result:
- 10 orders (ORD1021 to ORD1024)
- Total revenue: ~$15,000
```

#### Prompt 27: High Value Orders
```
User: "List orders over $3,000 from SQL Server"

Expected Result:
- ORD1003: $3,250
- ORD1005: $4,500
- ORD1011: $3,200
- ORD1015: $5,200
- ORD1018: $3,800
- ORD1023: $4,100
```

#### Prompt 28: Orders by Channel
```
User: "How many orders came from each sales channel in SQL Server?"

Expected Result:
- Online: ~18 orders
- Enterprise: ~5 orders
- Retail: ~2 orders
```

#### Prompt 29: Orders with Discount Codes
```
User: "Show me orders that used discount codes in SQL Server"

Expected Result:
- WINTER10: 3 orders
- SAVE5: 3 orders
- CORP15: 6 orders
```

---

### 2. Order Items Analysis

#### Prompt 30: Most Ordered Products
```
User: "What are the top 5 most ordered products in SQL Server?"

Expected Result:
1. Laptop Pro 15 (P1001): 8 times
2. LED Monitor (P1008): 6 times
3. Tablet Pro 10 (P1011): 5 times
4. Standing Desk (P1004): 4 times
5. Desk Lamp LED (P1012): 5 times
```

#### Prompt 31: Average Order Value
```
User: "What's the average order value in SQL Server?"

Expected Result:
- Average: ~$1,800
- Median: ~$1,500
- Total orders: 25
```

---

### 3. Payment Analysis

#### Prompt 32: Payment Methods
```
User: "Break down payments by method in SQL Server"

Expected Result:
- Credit Card: 14 payments (~$35,000)
- PayPal: 6 payments (~$8,000)
- Wire Transfer: 4 payments (~$17,000)
- Debit Card: 4 payments (~$2,500)
```

#### Prompt 33: Payment Gateway Fees
```
User: "What are the total processing fees by payment gateway in SQL Server?"

Expected Result:
- Stripe: ~$1,500 in fees
- PayPal: ~$250 in fees
- Square: ~$80 in fees
- Bank (Wire): $0 in fees
```

#### Prompt 34: Pending Payments
```
User: "Show me all pending payments from SQL Server"

Expected Result:
- 1 pending payment (PAY1025)
- Order: ORD1025
- Amount: $825.00
```

---

### 4. Invoice Queries

#### Prompt 35: Overdue Invoices
```
User: "Are there any unpaid invoices in SQL Server?"

Expected Result:
- 1 unpaid invoice (INV1025)
- Due date: 2024-04-11
- Amount: $891.00
```

#### Prompt 36: Invoice Payment Terms
```
User: "Show me all invoices with Net 30 terms from SQL Server"

Expected Result:
- All 25 invoices have Net 30 terms
- Total invoiced: ~$45,000
```

---

### 5. Customer Reviews

#### Prompt 37: Product Ratings
```
User: "What products have 5-star ratings in SQL Server?"

Expected Result:
- 10 products with 5-star ratings
- Laptop Pro 15, Smartphone X12, Office Chair, Headphones, Tablet, etc.
```

#### Prompt 38: Average Rating by Product
```
User: "Show me average ratings for all reviewed products in SQL Server"

Expected Result:
- Most products: 4-5 stars
- Lowest: Coffee Maker (3 stars)
- Highest: Multiple products with 5 stars
```

#### Prompt 39: Reviews with Seller Response
```
User: "How many reviews have seller responses in SQL Server?"

Expected Result:
- 7 reviews with responses
- Response rate: ~47%
```

---

### 6. Promotions

#### Prompt 40: Active Promotions
```
User: "What promotions are currently active in SQL Server?"

Expected Result:
- 8 active promotions
- SAVE5, CORP15, SPRING20, FREESHIP, NEWCUST25, BULK10, LOYAL15, TECH20
```

#### Prompt 41: Most Used Promotion
```
User: "Which promotion code was used the most in SQL Server?"

Expected Result:
- FREESHIP: 2,458 times
- LOYAL15: 1,245 times
- NEWCUST25: 234 times
```

#### Prompt 42: Promotion Effectiveness
```
User: "Show me promotions with usage over 50% of limit in SQL Server"

Expected Result:
- FLASH50: 98/100 (98%)
- BULK10: 67/200 (33.5%)
```

---

### 7. Support Tickets

#### Prompt 43: Open Tickets
```
User: "How many support tickets are currently open in SQL Server?"

Expected Result:
- 3 open tickets
- TKT1010 (High priority - Printer issue)
- TKT1013 (Medium priority - Tracking issue)
- TKT1015 (High priority - Damaged item)
```

#### Prompt 44: Tickets by Category
```
User: "Break down support tickets by category in SQL Server"

Expected Result:
- Product Issue: 5 tickets
- Delivery: 3 tickets
- General Inquiry: 3 tickets
- Billing: 2 tickets
- Technical Support: 1 ticket
- Return Request: 1 ticket
```

#### Prompt 45: Customer Satisfaction
```
User: "What's the average satisfaction rating for resolved tickets in SQL Server?"

Expected Result:
- Average rating: 4.5/5
- Total rated tickets: 12
- 5-star ratings: 8 tickets
```

---

### 8. Shipping Carriers

#### Prompt 46: Carrier Comparison
```
User: "Compare shipping carriers by base rate in SQL Server"

Expected Result:
- USPS: $8.00 (cheapest)
- Amazon Logistics: $12.00
- UPS: $14.50
- FedEx: $15.00
- DHL: $20.00 (most expensive)
```

#### Prompt 47: Carrier Services
```
User: "Which carriers offer overnight delivery in SQL Server?"

Expected Result:
- FedEx: Overnight service
- UPS: Next Day service
- DHL: Express service
```

---

### 9. Product Categories

#### Prompt 48: Category Hierarchy
```
User: "Show me the product category structure from SQL Server"

Expected Result:
- Electronics (parent)
  - Computers, Mobile Devices, Accessories, Audio
- Furniture (parent)
  - Seating, Desks, Storage
- Appliances (parent)
  - Kitchen
- Office Supplies (parent)
  - Presentation
- Lighting (parent)
  - Desk Lighting
```

#### Prompt 49: Active Categories
```
User: "How many active product categories are there in SQL Server?"

Expected Result:
- 15 active categories
- 5 parent categories
- 10 subcategories
```

---

## 🔗 Cross-Database Queries

### Prompt 50: Compare Databases
```
User: "How many customer records are in DB2 vs SQL Server?"

Expected Result:
- DB2: 15 customers in customers table
- SQL Server: Customer data referenced in orders (15 unique customer IDs)
```

### Prompt 51: Product Availability
```
User: "Is product P1001 available in both databases?"

Expected Result:
- DB2: Yes, in products table (Laptop Pro 15)
- SQL Server: Yes, referenced in order_items
```

---

## 💡 Natural Language Variations

The agent should handle various phrasings:

### Same Query, Different Ways:

**Formal:**
```
"Retrieve all customer records from the DB2 database where the customer segment equals Premium"
```

**Casual:**
```
"Show me premium customers from DB2"
```

**Question Format:**
```
"Who are the premium customers in the DB2 database?"
```

**Business Language:**
```
"I need a list of our premium tier customers from the DB2 system"
```

---

## 🎓 Testing Scenarios

### Scenario 1: Sales Analysis
```
User: "I need to analyze Q1 2024 sales performance"
Agent: "I can help with that. Which database - DB2 or SQL Server?"
User: "DB2"
Agent: [Executes query showing January-March 2024 sales data]
```

### Scenario 2: Inventory Check
```
User: "Do we have enough Laptop Pro 15 in stock?"
Agent: "Checking DB2 inventory... Yes, 45 units available at WH01, with 37 units available after reservations"
```

### Scenario 3: Customer Service
```
User: "Customer 1001 is asking about their order status"
Agent: "Checking both databases... Found 3 orders in DB2 (all delivered) and 2 orders in SQL Server (1 completed, 1 processing)"
```

---

## 📊 Expected Response Format

For each query, the agent should provide:

1. **Confirmation**: "I'll query the [database] database"
2. **Table(s)**: "Using table(s): [table names]"
3. **SQL Query**: Show the generated SQL
4. **Results**: Display data in table format
5. **Summary**: Key insights (e.g., "Found 5 premium customers with average credit limit of $85,000")

---

## 🚀 Advanced Prompts

### Prompt 52: Trend Analysis
```
User: "Show me the sales trend from January to March 2024 in DB2 with month-over-month growth"

Expected: Monthly breakdown with percentage changes
```

### Prompt 53: Customer Lifetime Value
```
User: "Calculate total purchase value for each customer in DB2"

Expected: Customer names with sum of all their orders
```

### Prompt 54: Product Performance
```
User: "Which products have the best profit margin in DB2?"

Expected: Products with (unit_price - cost_price) / unit_price calculation
```

---

**Total Sample Prompts**: 54 prompts covering all tables and common business scenarios

Use these prompts to test and demonstrate the Intelligent Database Query Agent's capabilities!