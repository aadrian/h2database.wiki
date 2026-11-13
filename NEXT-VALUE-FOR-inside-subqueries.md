The SQL standard **does not allow** `NEXT VALUE FOR` inside a subquery, and the H2 documentation ("The next value of the sequence is generated only once for each processed row") **does not say what it does there**. H2 accepts it, and H2 1.4.200 and H2 2.x give different results. This page shows the three underlying problems (A, B, C) and the decision needed for each. "H2 2.x master" is the current master branch (November 2026); H2 2.1.214 and 2.5.252 give the same results.

## Cases

The full statements are [at the end of this page](#statements). Each case selects four orders (101 to 104) of three customers and draws a number in a subquery per order:

**A.** An invoice number for each order of an active customer, in a correlated subquery:
`(SELECT NEXT VALUE FOR INVOICE_SEQ FROM CUSTOMERS C WHERE C.ID = O.CUSTOMER_ID AND C.ACTIVE)`

**B.** An invoice code built from the order's customer and the next number, in a subquery without FROM:
`(SELECT 'INV-' || O.CUSTOMER_ID || '-' || NEXT VALUE FOR INVOICE_CODE_SEQ)`

**C.** An export batch number, in a subquery that does not depend on the order:
`(SELECT NEXT VALUE FOR EXPORT_BATCH_SEQ FROM EXPORT_SETTINGS)`

## Results

Orders are 101 to 104; values are listed in order of the order number.

| # | Problem | SQL standard | H2 documentation | H2 1.4.200 | H2 2.x master |
|---|---|---|---|---|---|
| A | Correlated subquery: one value for all outer rows | Not allowed (6.14 Syntax Rule 1) | "generated only once for each processed row" | 1, 2, 3, 4 | 1, 1, 1, 1 |
| B | Subquery without FROM that uses the outer row: one value for all rows | Not allowed (6.14 Syntax Rule 1) | "generated only once for each processed row" | INV-1-1, INV-2-2, INV-3-3, INV-1-4 | INV-1-1, INV-2-1, INV-3-1, INV-1-1 |
| C | Uncorrelated subquery: H2 accepts a placement the standard forbids, without a documented meaning | Not allowed (6.14 Syntax Rule 1) | Not specified | 1, 2, 3, 4 | 1, 1, 1, 1 |

## Causes

- **A:** H2 remembers the value per command and row number. A subquery that runs again for the next outer row starts its row numbers at 1 again and gets the remembered value. The same cause gives [#3483](https://github.com/h2database/h2database/issues/3483) (recursive common table expression). With `INSERT ... SELECT` into a primary key column, statement A fails with a duplicate key error.
- **B:** the optimizer replaces a subquery without FROM by its expression; the moved `NEXT VALUE FOR` still belongs to the replaced subquery, which never runs. A fix of A alone does not change B.
- **C:** H2 2.x master rejects `NEXT VALUE FOR` only in grouped queries (2.5.252 and earlier accept those too); the standard also forbids it in subqueries, views, common table expressions, search conditions (WHERE, ON), CASE expressions, ORDER BY, aggregate and window functions and DISTINCT queries. The result of statement C comes from the same cause as A, so a fix of A also changes C.

## What should H2 do?

For each of A, B and C, one option has to be adopted:

| Case | 1. SQL standard | 2. As H2 1.4.200 | 3. As H2 2.x master | 4. Something else |
|---|---|---|---|---|
| A | Error | Each order gets its own number: 1, 2, 3, 4 | All orders get number 1 | ? |
| B | Error | Each order gets its own number: INV-1-1, INV-2-2, INV-3-3, INV-1-4 | All orders get number 1: INV-1-1, INV-2-1, INV-3-1, INV-1-1 | ? |
| C | Error | Each order gets its own batch: 1, 2, 3, 4 | One batch for all orders: 1, 1, 1, 1 | ? |

Whichever option is adopted, the documentation of the [sequence value expression](https://h2database.com/html/grammar.html#sequence_value_expression) has to state the behaviour for that case precisely: where `NEXT VALUE FOR` is rejected, and where it is accepted, how many values a statement draws. Comments and votes: https://github.com/h2database/h2database/issues/4569

## What the SQL standard and the H2 documentation say

- SQL standard (ISO/IEC 9075-2, 6.14): `NEXT VALUE FOR` is allowed only directly in a top-level `SELECT` list, `INSERT`, `UPDATE` and `MERGE`. Not in subqueries, views, WHERE, ON, CASE or ORDER BY.
- SQL standard (4.22.2): one value per row; all uses of the same sequence in that row get the same value.
- H2 documentation: "The next value of the sequence is generated only once for each processed row." It does not say what that means inside a subquery.

## Sources

- ISO/IEC 9075-2 working drafts 2003 (5WD-02-Foundation-2003-09, subclause 6.13) and 2011 (7IWD2-02-Foundation-2011-12, subclause 6.14), plain text: https://github.com/JakeWheat/sql-overview
- ISO/IEC 9075-1:2011 final draft (definition of "directly contains", subclause 6.3.3.1 "Syntactic containment"): http://www.jtc1sc32.org/doc/N2151-2200/32N2153T-text_for_ballot-FDIS_9075-1.pdf
- SQL:2016 Syntax Rules 1 and 2 as quoted in vsql: https://github.com/elliotchance/vsql/issues/562 and https://github.com/elliotchance/vsql/issues/544
- H2 grammar, sequence value expression: https://h2database.com/html/grammar.html#sequence_value_expression

## Statements

Run the setup once on an empty database (for example `jdbc:h2:mem:test` in the H2 Console), then the three statements. Each statement uses its own sequence; running a statement again continues its sequence.

```sql
CREATE TABLE CUSTOMERS       (ID INT PRIMARY KEY, NAME VARCHAR(20), ACTIVE BOOLEAN);
CREATE TABLE ORDERS          (ID INT PRIMARY KEY, CUSTOMER_ID INT);
CREATE TABLE EXPORT_SETTINGS (ID INT);

INSERT INTO CUSTOMERS VALUES
    (1, 'Acme',    TRUE),
    (2, 'Globex',  TRUE),
    (3, 'Initech', TRUE);
INSERT INTO ORDERS VALUES
    (101, 1),
    (102, 2),
    (103, 3),
    (104, 1);
INSERT INTO EXPORT_SETTINGS VALUES
    (1);

CREATE SEQUENCE INVOICE_SEQ;
CREATE SEQUENCE INVOICE_CODE_SEQ;
CREATE SEQUENCE EXPORT_BATCH_SEQ;
```

```sql
-- A: Invoice numbers for the orders of active customers (correlated subquery)
SELECT O.ID AS ORDER_ID,
       (SELECT NEXT VALUE FOR INVOICE_SEQ
          FROM CUSTOMERS C
         WHERE C.ID = O.CUSTOMER_ID
           AND C.ACTIVE) AS INVOICE_NO
  FROM ORDERS O
 ORDER BY O.ID;

-- B: Invoice codes built from the customer and the next number (subquery without FROM)
SELECT O.ID AS ORDER_ID,
       (SELECT 'INV-' || O.CUSTOMER_ID || '-' || NEXT VALUE FOR INVOICE_CODE_SEQ) AS INVOICE_CODE
  FROM ORDERS O
 ORDER BY O.ID;

-- C: One export batch number for all exported orders (uncorrelated subquery)
SELECT O.ID AS ORDER_ID,
       (SELECT NEXT VALUE FOR EXPORT_BATCH_SEQ
          FROM EXPORT_SETTINGS) AS BATCH_NO
  FROM ORDERS O
 ORDER BY O.ID;
```
