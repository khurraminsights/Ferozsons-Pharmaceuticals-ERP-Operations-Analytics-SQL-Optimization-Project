# Ferozsons | Pharmaceutical ERP Operations Analytics

**SQL Server · ERP reporting scenario · Inventory controls · Procurement and payment exceptions**

An independent pharmaceutical ERP case study exploring how SQL-based reporting can support order fulfillment, stock visibility and operational exception management. The project uses demonstration records, not actual Ferozsons Pharmaceuticals data or access to its internal systems.

<img alt="Pharmaceutical ERP analytics preview" src="https://github.com/user-attachments/assets/f91de5a1-0ffb-4e9b-8d53-10bc4437f3a0" />

## Project files

- [SQL implementation](./FerozsonsPharmaceuticals%3B.sql) — original schema, sample inserts, trigger and analytical queries.
- [Case study PDF](./Ferozsons%20Pharmaceuticals%20Analysis.pdf) · [Presentation](./Ferozsons%20Pharmaceuticals%20Portfolio.pptx)
- [Project overview](./Portfolio%20Project%20Overview.txt)

## Business questions and implementation

| Question | Evidence in the SQL |
|---|---|
| How can stock deductions respond to order-line inserts? | AFTER INSERT trigger on OrderDetails updates Inventory.Stockin |
| Which orders lack payment or may be partly paid? | Orders LEFT JOIN Payments and Customers |
| Which stock records are below a threshold? | Inventory joined to Products and Suppliers, ordered by expected delivery time |
| Which orders remain unshipped? | ShippingDate IS NULL as an exception condition |
| Which payment exceptions may delay shipment? | Payment and shipping filters combined |

## Relational design

The script models Products, Employees, Suppliers, Sales, Inventory, Customers, Orders, Departments, Payments, Shippers and OrderDetails. Primary and foreign keys, inner/outer joins, ordering and filtering are the principal implemented techniques. Separate order and order-line grain is essential to reliable metrics.

## Code review and analytical safeguards

The original script is an exploratory implementation, not a tested production ERP.

- The trigger joins inserted order lines directly to inventory. A multi-row insert for the same product requires aggregation by ProductID; the printed low-stock alert does not prevent overselling.
- Payment exceptions should aggregate all payments per OrderID before comparing with the order total. A row-level payment join may misclassify split payments.
- The department query compares EmployeeID with DepartmentID, which are different business keys. A valid employee-to-department mapping is needed.
- Some schema objects appear before their referenced tables; review creation order, batch separators, seed identifiers and column names before executing.
- Supplier expected delivery time is a planned attribute, not evidence of historical on-time delivery performance.

The proposed controls are design recommendations, not changes to the original SQL. Query optimization would require execution plans, repeatable benchmarks and checks that revised results reconcile to the same row counts and totals.

## Review workflow

Inspect the PDF and SQL; use an isolated test database, run schema components in dependency order and verify sample records before analysis. Test single and multiple order-line inserts and payment scenarios separately. No ERP integration, inventory accuracy improvement or quantified speedup is claimed.

---
**Khurram Naveed** · [Portfolio](https://khurraminsights.github.io/Portfolio-/) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/) · [GitHub](https://github.com/khurraminsights)
