### For Online Assessments and Interviews — with an Accenture-focused 10-day plan

You don't know SQL yet. That's fine — this guide assumes nothing and builds you up to "can answer any OA MCQ and write basic-to-medium queries" in 10 days. It has four parts:

- **Part 0** — What Accenture's OA actually tests (so you don't waste time on the wrong things)
- **Part 1** — DBMS theory, for the MCQ half of the test
- **Part 2** — SQL syntax, from absolute scratch
- **Part 3** — The exact query patterns that get reused across almost every company's OA
- **Part 4** — How to solve "predict the output" MCQs, plus a cheat sheet and a 10-day plan

---

## Part 0 — What Accenture's OA actually tests

Accenture's fresher hiring (ASE / Advanced ASE tracks) runs four online stages in one sitting, in this order: a spoken-English Communication Assessment, a Cognitive Ability test (reasoning + verbal), a Technical Assessment, and a Coding round. The Technical Assessment is where SQL/DBMS lives — it's an MCQ round covering **pseudocode analysis** (the biggest chunk), **CS fundamentals** (networking basics, DBMS — SQL queries, normalization, primary/foreign keys — plus OOP and basic security), and a smaller **MS Office** section. Unlike the Cognitive and Coding rounds, this Technical Assessment is a "reference round" — it doesn't gate you on its own, but your performance feeds directly into how deep the interviewer goes in your later Technical Interview, so it's not safe to skip.

That Technical Interview (if you clear the earlier stages) circles back to the same territory conversationally: expect questions like _"how would you find the second-highest salary?"_, _"what's the difference between INNER and OUTER JOIN?"_, _"how do you ensure normalization / data integrity?"_, _"how do you handle duplicate records?"_, and _"what are the advantages of stored procedures?"_ — alongside a walkthrough of PK/FK concepts and normalization forms.

**What this means for your prep:**

1. You need **DBMS theory** solid enough for rapid-fire MCQs (Part 1).
2. You need to be able to **read a SQL query and know its output without running it** — that's the dominant OA question format, not "write a query from scratch" (Part 2 + Part 4).
3. You should still be able to **write** the 8–10 classic queries (second-highest salary, department-wise aggregates, joins with no match, etc.) because they show up both as OA fill-in-the-query questions and as interview questions verbatim (Part 3).
4. This same skill set — SQL MCQs + DBMS theory + basic query writing — is also exactly what TCS NQT, Infosys, Wipro, Cognizant, and Capgemini test, so this guide isn't Accenture-only; Part 0 just tells you where to weight your last 10 days.

---

## Part 1 — DBMS Concepts (for the theory MCQs)

### 1.1 DBMS vs RDBMS

A **DBMS** is software that stores and manages data (examples: file-based systems, hierarchical DBs). An **RDBMS** (Relational DBMS — MySQL, PostgreSQL, Oracle, SQL Server) is a DBMS that stores data specifically as **tables (relations)** with rows and columns, and enforces relationships between tables using keys. Almost every OA question about "SQL" is really about an RDBMS.

|DBMS|RDBMS|
|---|---|
|Data stored as files|Data stored as tables|
|No relationships between data|Relationships enforced via keys|
|No/weak normalization|Normalization supported|
|Example: XML/flat-file DB|Example: MySQL, Oracle, PostgreSQL|

### 1.2 The ER Model (Entity-Relationship)

Before a database is built, it's designed as an **ER diagram**:

- **Entity** — a real-world object you store data about (e.g., Employee, Department).
- **Attribute** — a property of an entity (e.g., name, salary). Attributes can be simple, composite (name → first+last), derived (age from DOB), or multi-valued (phone numbers).
- **Relationship** — how two entities connect (e.g., an Employee _works in_ a Department).
- **Cardinality** — how many instances relate: **1:1**, **1:M**, **M:N**. E.g., one Department has many Employees (1:M); a Student can enroll in many Courses and vice versa (M:N).

### 1.3 Keys — the single most-tested DBMS topic

|Key|Meaning|
|---|---|
|**Candidate Key**|Any column (or minimal set of columns) that could uniquely identify a row. A table can have several.|
|**Primary Key (PK)**|The candidate key actually chosen to identify rows. Cannot be NULL, cannot repeat, exactly one per table.|
|**Alternate Key**|Candidate keys _not_ chosen as the primary key.|
|**Super Key**|Any set of columns that uniquely identifies a row — including extra, unnecessary columns. Every candidate key is a super key, but not vice versa.|
|**Composite Key**|A primary key made of more than one column together.|
|**Foreign Key (FK)**|A column in one table that refers to the Primary Key of another table. This is what _links_ tables and enforces referential integrity. FK **can** be NULL and **can** repeat.|

> **Classic MCQ trap:** "PRIMARY KEY vs UNIQUE KEY" — a table can have only **one** PRIMARY KEY but **multiple** UNIQUE keys; PRIMARY KEY never allows NULL, UNIQUE key allows **one** NULL (in most RDBMS).

### 1.4 Normalization — the second most-tested topic

Normalization removes **redundancy** and **anomalies** (insertion, update, deletion anomalies) by splitting tables based on **functional dependencies** (a functional dependency A → B means: given a value of A, B's value is fixed).

|Normal Form|Rule|Fixes|
|---|---|---|
|**1NF**|Every column holds atomic (indivisible) values; no repeating groups/multi-valued columns.|Removes multi-valued attributes|
|**2NF**|Must be in 1NF, and every non-key column depends on the **whole** primary key (not just part of a composite key).|Removes partial dependency|
|**3NF**|Must be in 2NF, and no non-key column depends on another non-key column.|Removes transitive dependency|
|**BCNF**|Stricter 3NF: for every functional dependency A → B, A must be a super key.|Handles rare edge cases 3NF misses|

**Worked example (this exact style appears in MCQs):**

`StudentCourse(StudentID, StudentName, CourseID, CourseName, Instructor)`

- Not in 2NF if `StudentID` + `CourseID` together form the key, but `StudentName` depends only on `StudentID` (partial dependency) → split into `Student(StudentID, StudentName)` and `Enrollment(StudentID, CourseID)`.
- Not in 3NF if `Instructor` depends on `CourseID`, not on the key directly (transitive) → split `CourseID → Instructor` into its own `Course(CourseID, CourseName, Instructor)` table.

**Remember the memory hook:** _"The key, the whole key, and nothing but the key"_ — 2NF = whole key, 3NF = nothing but the key.

### 1.5 ACID Properties (transactions)

|Property|Meaning|
|---|---|
|**Atomicity**|A transaction is all-or-nothing — either every step happens, or none do.|
|**Consistency**|A transaction takes the DB from one valid state to another valid state (rules/constraints are never violated).|
|**Isolation**|Concurrent transactions don't interfere with each other's intermediate state.|
|**Durability**|Once committed, changes survive even a crash.|

### 1.6 Transactions & Concurrency (lighter, but still MCQ'd)

- **Transaction states:** Active → Partially Committed → Committed, or Active → Failed → Aborted.
- **`COMMIT`** saves a transaction permanently; **`ROLLBACK`** undoes it.
- **Deadlock:** two transactions each wait forever for a resource the other is holding. Prevented via lock ordering, timeouts, or deadlock-detection algorithms.
- **Locks:** shared (read) locks vs exclusive (write) locks.

### 1.7 Indexing

An **index** is a lookup structure (commonly a B-Tree) built on a column to speed up searches — at the cost of extra storage and slower writes (every INSERT/UPDATE must also update the index).

- **Clustered index:** determines the _physical_ order of rows on disk. Only **one** per table (usually the primary key).
- **Non-clustered index:** a separate structure pointing back to rows; a table can have **many**.

### 1.8 Views

A **view** is a saved SQL query that behaves like a virtual table — it doesn't store data itself (usually), just the query definition. Used to simplify complex queries, restrict access to certain columns, or present a consistent interface.

### 1.9 Joins — theory recap (syntax is in Part 2)

|Join|Returns|
|---|---|
|INNER JOIN|Only rows that match in both tables|
|LEFT (OUTER) JOIN|All rows from the left table, matched rows from the right (NULL where no match)|
|RIGHT (OUTER) JOIN|All rows from the right table, matched rows from the left|
|FULL (OUTER) JOIN|All rows from both, matched where possible|
|SELF JOIN|A table joined with itself (e.g., employee-to-manager)|
|CROSS JOIN|Every row of table A paired with every row of table B (Cartesian product)|

### Migrations
- **Migration:** A recorded change to a database’s structure, similar to a Git commit for a database schema.
- **Why migrations matter:** Requirements change, bugs need fixing, and new features need new tables or columns.
- **Make changes incrementally:** Prefer several small changes over one large, risky change.
- **Keep migrations safe:** Check what application code and other systems depend on before changing the schema.
- **Make them reversible:** Provide a way to undo a change when possible.
- **Backward compatibility:** Keep old schema elements available while running code still needs them.
- **Example risk:** Renaming `people` to `users` breaks queries that still reference `people`.
- **Safer rollout:** Add the new structure, update the application, move usage to the new structure, then remove the old structure later.
- **Main idea:** Database migrations are powerful changes, so plan and apply them carefully.
---

## Part 2 — SQL From Zero

### 2.1 The five command categories

|Category|Stands for|Commands|Purpose|
|---|---|---|---|
|**DDL**|Data Definition Language|`CREATE`, `ALTER`, `DROP`, `TRUNCATE`|Define/change table structure|
|**DML**|Data Manipulation Language|`INSERT`, `UPDATE`, `DELETE`|Change the actual data|
|**DQL**|Data Query Language|`SELECT`|Read data|
|**DCL**|Data Control Language|`GRANT`, `REVOKE`|Permissions|
|**TCL**|Transaction Control Language|`COMMIT`, `ROLLBACK`, `SAVEPOINT`|Manage transactions|

> **MCQ trap:** `DELETE` (DML, removes rows, can be rolled back, can use WHERE) vs `TRUNCATE` (DDL, removes _all_ rows instantly, usually can't be rolled back, resets identity) vs `DROP` (DDL, removes the _whole table structure_).

### 2.2 Creating and changing tables

```sql
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY,
    emp_name    VARCHAR(50) NOT NULL,
    department_id INT,
    salary      DECIMAL(10,2),
    manager_id  INT,
    hire_date   DATE,
    FOREIGN KEY (department_id) REFERENCES Departments(department_id)
);

ALTER TABLE Employees ADD email VARCHAR(100);      -- add a column
ALTER TABLE Employees DROP COLUMN email;           -- remove a column
DROP TABLE Employees;                              -- delete the table entirely
```

### 2.3 Inserting, updating, deleting data

```sql
INSERT INTO Employees (emp_id, emp_name, department_id, salary, manager_id, hire_date)
VALUES (1, 'Asha Rao', 10, 55000, NULL, '2022-06-01');

UPDATE Employees SET salary = salary * 1.1 WHERE department_id = 10;

DELETE FROM Employees WHERE emp_id = 1;
```

### 2.4 SELECT — the workhorse

```sql
SELECT emp_name, salary FROM Employees;                 -- specific columns
SELECT * FROM Employees;                                -- all columns
SELECT DISTINCT department_id FROM Employees;            -- unique values only
SELECT * FROM Employees WHERE salary > 50000;             -- filter rows
SELECT * FROM Employees ORDER BY salary DESC;              -- sort (ASC is default)
SELECT * FROM Employees ORDER BY salary DESC LIMIT 5;       -- top 5 (MySQL/Postgres)
-- SQL Server equivalent: SELECT TOP 5 * FROM Employees ORDER BY salary DESC;
```

### 2.5 Operators used in WHERE

|Operator|Example|Meaning|
|---|---|---|
|Comparison|`salary > 50000`|standard `= <> < > <= >=`|
|`AND` / `OR` / `NOT`|`salary > 50000 AND department_id = 10`|combine conditions|
|`BETWEEN`|`salary BETWEEN 40000 AND 60000`|inclusive range|
|`IN`|`department_id IN (10, 20, 30)`|matches any value in the list|
|`LIKE`|`emp_name LIKE 'A%'`|pattern match (`%` = any chars, `_` = one char)|
|`IS NULL` / `IS NOT NULL`|`manager_id IS NULL`|NULL check — **never use `= NULL`**, it always evaluates to unknown|

### 2.6 Aggregate functions + GROUP BY + HAVING

Aggregate functions collapse many rows into one value: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

```sql
SELECT department_id, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department_id
HAVING COUNT(*) > 3
ORDER BY avg_salary DESC;
```

**`WHERE` filters rows _before_ grouping. `HAVING` filters groups _after_ aggregation.** This distinction is a favorite MCQ — `WHERE COUNT(*) > 3` is a syntax error; `HAVING` is required.

### 2.7 ⭐ The most important thing for "predict the output" MCQs: query execution order

SQL is _written_ as `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY`, but it does **not execute** in that order. It actually runs as:

```
1. FROM        (get the base table(s), including JOINs)
2. WHERE       (filter individual rows)
3. GROUP BY    (form groups)
4. HAVING      (filter groups)
5. SELECT      (pick/compute columns — aliases become available here)
6. ORDER BY    (sort the final result)
7. LIMIT       (cut down to N rows)
```

This is why you **can't** use a column alias defined in `SELECT` inside a `WHERE` clause, but **can** use it in `ORDER BY` — `WHERE` runs before `SELECT` computes the alias, `ORDER BY` runs after. Almost every "why does this query fail / what's the output" MCQ is testing whether you know this order.

### 2.8 JOINS — with a worked example

Sample data:

**Employees**

|emp_id|emp_name|department_id|
|---|---|---|
|1|Asha|10|
|2|Ravi|20|
|3|Meera|NULL|

**Departments**

|department_id|department_name|
|---|---|
|10|Sales|
|20|Tech|
|30|HR|

```sql
-- INNER JOIN: only Asha and Ravi appear (Meera has no dept, HR has no employee)
SELECT e.emp_name, d.department_name
FROM Employees e
INNER JOIN Departments d ON e.department_id = d.department_id;

-- LEFT JOIN: all employees, Meera's department_name shows as NULL
SELECT e.emp_name, d.department_name
FROM Employees e
LEFT JOIN Departments d ON e.department_id = d.department_id;

-- Employees with NO department (classic "anti-join" pattern)
SELECT e.emp_name
FROM Employees e
LEFT JOIN Departments d ON e.department_id = d.department_id
WHERE d.department_id IS NULL;

-- SELF JOIN: employee paired with their manager's name
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM Employees e
LEFT JOIN Employees m ON e.manager_id = m.emp_id;
```

### 2.9 Subqueries

A query nested inside another query.

```sql
-- Non-correlated: inner query runs once, independently
SELECT emp_name FROM Employees
WHERE salary > (SELECT AVG(salary) FROM Employees);

-- Correlated: inner query re-runs for every outer row (references outer table)
SELECT emp_name, salary, department_id
FROM Employees e
WHERE salary > (
    SELECT AVG(salary) FROM Employees WHERE department_id = e.department_id
);
```

### 2.10 Set operations

```sql
SELECT emp_name FROM Employees_2024
UNION                              -- combines results, removes duplicates
SELECT emp_name FROM Employees_2025;

SELECT emp_name FROM Employees_2024
UNION ALL                          -- combines results, KEEPS duplicates (faster)
SELECT emp_name FROM Employees_2025;

-- INTERSECT: rows in both queries. MINUS/EXCEPT: rows in first query but not second.
```

Rule: both SELECTs need the **same number of columns** with compatible data types.

### 2.11 Window functions (increasingly common in OAs — used for ranking problems)

```sql
SELECT emp_name, department_id, salary,
    RANK()       OVER (ORDER BY salary DESC)                       AS overall_rank,
    DENSE_RANK() OVER (ORDER BY salary DESC)                       AS dense_rank_val,
    ROW_NUMBER() OVER (ORDER BY salary DESC)                       AS row_num,
    RANK()       OVER (PARTITION BY department_id ORDER BY salary DESC) AS rank_within_dept
FROM Employees;
```

- `ROW_NUMBER()` — always unique, 1,2,3,4... even for ties.
- `RANK()` — ties get the same rank, but **skips** the next number (1,2,2,4).
- `DENSE_RANK()` — ties get the same rank, **no gap** (1,2,2,3).
- `PARTITION BY` restarts the ranking within each group (like GROUP BY, but keeps all rows visible).
- `LAG()` / `LEAD()` — read the previous/next row's value without a self-join.

### 2.12 Constraints

|Constraint|Purpose|
|---|---|
|`PRIMARY KEY`|uniquely identifies each row; no NULLs|
|`FOREIGN KEY`|links to another table's PK; enforces referential integrity|
|`UNIQUE`|no duplicate values, but NULL allowed|
|`NOT NULL`|column must always have a value|
|`CHECK`|value must satisfy a condition, e.g. `CHECK (salary > 0)`|
|`DEFAULT`|value used when none is provided|

### 2.13 Common string / date functions (know these exist, syntax varies slightly by RDBMS)

`UPPER()`, `LOWER()`, `LENGTH()`/`LEN()`, `SUBSTRING()`, `CONCAT()`, `TRIM()`, `REPLACE()` — string functions. `CURRENT_DATE`, `DATEDIFF()`, `DATE_ADD()`, `EXTRACT(YEAR FROM date_col)` — date functions.

---

## Part 3 — Classic query patterns (write these cold — they repeat across every OA)

**1. Nth highest salary**

```sql
-- Works everywhere, easiest to explain in an interview
SELECT DISTINCT salary
FROM Employees
ORDER BY salary DESC
LIMIT 1 OFFSET (N-1);   -- for N = 2 (second highest): OFFSET 1

-- Window-function version (handles ties correctly, no duplicate skipping issue)
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employees
) t WHERE rnk = N;
```

**2. Find duplicate rows** (e.g., duplicate emp_name entries)

```sql
SELECT emp_name, COUNT(*) FROM Employees GROUP BY emp_name HAVING COUNT(*) > 1;
```

**3. Employees earning more than their manager** (self join)

```sql
SELECT e.emp_name AS employee
FROM Employees e
JOIN Employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

**4. Department with the highest average salary**

```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department_id
ORDER BY avg_salary DESC
LIMIT 1;
```

**5. Highest-paid employee per department (a very common "trick" question)**

```sql
SELECT emp_name, department_id, salary FROM (
    SELECT emp_name, department_id, salary,
           ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM Employees
) t WHERE rn = 1;
```

**6. Customers/employees with no matching orders/department** — the LEFT JOIN + `IS NULL` pattern shown in Part 2.8.

**7. Count of rows per category, only categories above a threshold** — the `GROUP BY ... HAVING` pattern in Part 2.6.

---

## Part 4 — Solving "predict the output" MCQs, plus cheat sheet

### 4.1 Strategy for output-prediction questions

1. **Identify the query type first** — is it a plain SELECT, a JOIN, a GROUP BY, or nested? That tells you which execution-order rule (2.7) to apply.
2. **Mentally build the FROM result first** (including any JOIN), _then_ apply WHERE, _then_ GROUP BY, _then_ HAVING, _then_ SELECT, _then_ ORDER BY — in that order, regardless of how the query is written.
3. **Watch for NULLs** — `NULL = NULL` is never true; `NULL` is excluded from `COUNT(column)` (but not `COUNT(*)`); any arithmetic with `NULL` gives `NULL`; `NULL` sorts first or last depending on the RDBMS.
4. **Watch for aggregate + non-aggregate columns mixed without GROUP BY** — many RDBMS either error or return unpredictable values; this is a frequent "which of these is invalid" MCQ.
5. **For JOIN output questions, count rows manually** on scrap paper for small sample tables — draw the two tables, match rows by the join condition by hand.
6. **For ties in RANK/DENSE_RANK/ROW_NUMBER**, re-derive Part 2.11's three rules rather than guessing.

### 4.2 One-page cheat sheet

|Need to...|Use|
|---|---|
|Remove duplicate rows from output|`SELECT DISTINCT`|
|Filter individual rows|`WHERE`|
|Filter grouped/aggregated results|`HAVING`|
|Combine two tables' columns side by side|`JOIN`|
|Stack two queries' rows on top of each other|`UNION` / `UNION ALL`|
|Get a running rank / position|`RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`|
|Compare a row to the previous/next row|`LAG()` / `LEAD()`|
|Uniquely identify a row|`PRIMARY KEY`|
|Link to another table|`FOREIGN KEY`|
|Undo uncommitted changes|`ROLLBACK`|
|Permanently save changes|`COMMIT`|
|Remove a table's structure entirely|`DROP`|
|Empty a table but keep its structure|`TRUNCATE`|
|Remove specific rows (undoable)|`DELETE ... WHERE`|

### 4.3 Ten-day plan (given your Accenture OA is ~10 days out)

|Day|Focus|
|---|---|
|1|Read Part 1 fully (DBMS theory). Write your own one-line definition for every bolded term — don't just re-read.|
|2|Re-do Part 1 as self-quiz (cover the right column, recall it). Focus hardest on Keys and Normalization — highest MCQ frequency.|
|3|Read Part 2.1–2.6 (DDL/DML basics, SELECT, WHERE, GROUP BY/HAVING). Actually type these queries somewhere (even a free online SQL sandbox like SQLZoo or W3Schools' Try-It editor) — typing beats reading.|
|4|Part 2.7 (execution order) until it's automatic, then Part 2.8 (joins) — draw the sample tables and joins by hand three times.|
|5|Part 2.9–2.13 (subqueries, set ops, window functions, constraints). Window functions are the highest-leverage newer topic.|
|6|Part 3 — write all 7 classic queries from memory, no peeking. Then check against the guide.|
|7|Timed practice: pull 20–25 mixed SQL/DBMS MCQs from any question bank and do them in 20 minutes (that's roughly the real time pressure).|
|8|Review every wrong answer from Day 7 — go back to the exact guide section for that topic and re-read only that.|
|9|Second timed MCQ set. Also rehearse saying out loud: "second highest salary," "INNER vs OUTER JOIN," "how normalization prevents anomalies," "stored procedure advantages" — these are the exact interview follow-ups.|
|10|Light day: re-read the cheat sheet (4.2) and Part 1's key/normalization tables once. Don't cram new material the day before — consolidate instead.|

---

_Good luck — the Technical Assessment round rewards speed and pattern-recognition more than depth, so timed practice (days 7 and 9) matters as much as first-pass learning._