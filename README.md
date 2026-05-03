# Executive Summary  
TCL (Transaction Control Language) and DCL (Data Control Language) are SQL subsets for transaction management and permission management, respectively. TCL includes commands such as `COMMIT`, `ROLLBACK`, and `SAVEPOINT` to control transaction boundaries and maintain ACID properties. For example, `COMMIT` makes changes permanent and visible to other users【14†L132-L140】, whereas `ROLLBACK` undoes changes and ends the transaction【14†L174-L178】. Savepoints allow partial rollbacks within a transaction【14†L254-L263】【50†L665-L673】. DCL includes `GRANT` and `REVOKE` for managing user privileges and roles. The `GRANT` statement assigns permissions, and the related `REVOKE` removes them【20†L738-L746】【20†L769-L771】. Views are virtual tables defined by `CREATE VIEW … AS SELECT …`; they encapsulate queries without storing data【24†L674-L683】. Some systems support materialized views, which store query results; for example, Oracle’s `CREATE MATERIALIZED VIEW` creates a physical copy of a query’s result【26†L10-L18】. Indexes (B-tree, hash, etc.) accelerate data retrieval. A *covering index* contains all columns needed by a query, eliminating extra table lookups【29†L117-L125】【32†L7-L10】. Unique constraints enforce distinct values via unique indexes【34†L150-L157】. Triggers are automated procedures bound to table events. In SQL (MySQL), triggers must be defined with `CREATE TRIGGER` and often require changing the statement delimiter when using compound bodies【37†L311-L320】. Triggers can be `BEFORE` or `AFTER` an event (INSERT/UPDATE/DELETE) and are specified `FOR EACH ROW` or `FOR EACH STATEMENT`. `OLD` and `NEW` pseudorecords give access to row data before and after changes【37†L288-L297】. Trigger execution flow is shown in the Mermaid diagrams below. Throughout, code examples (annotated) and tables compare syntax across MySQL, PostgreSQL, Oracle, and SQL Server, with best practices and cautions highlighted.  

## Transaction Control Language (TCL)  
- **Purpose:** Manage transactions to ensure atomic, consistent, isolated, durable (ACID) operations. Typical commands:  
  - `COMMIT` – end the current transaction, making all changes permanent (visible to others)【14†L132-L140】.  
  - `ROLLBACK` – undo all changes in the current transaction and end it【14†L174-L178】.  
  - `SAVEPOINT name` – mark a point within a transaction to allow partial rollback【14†L254-L263】【50†L665-L673】.  
  - `ROLLBACK TO SAVEPOINT name` – undo changes back to that savepoint without ending the transaction【50†L665-L673】.  
  - `RELEASE SAVEPOINT name` – remove the named savepoint (no effect on data)【50†L683-L689】.  
  - `BEGIN` or `START TRANSACTION` – explicitly start a transaction (DB-dependent).  
- **Execution Flow:** Transactions begin, perform DML operations (INSERT/UPDATE/DELETE), and end with either `COMMIT` (on success) or `ROLLBACK` (on error). Savepoints allow finer control (partial undo).  
  ```mermaid
  flowchart LR
      A(BEGIN TRANSACTION) --> B{Execute DML Statements}
      B -->|All Success| C[COMMIT Transaction]
      B -->|Any Error| D[ROLLBACK Transaction]
      C --> E[Transaction End]
      D --> E[Transaction End]
  ```  
- **Syntax and Examples:** SQL dialects vary:  
  - *MySQL:* autocommit is default; use `START TRANSACTION; ... COMMIT;` or `ROLLBACK;`. Savepoint example:  
    ```sql
    START TRANSACTION;  -- begin new transaction
    UPDATE accounts SET balance = balance - 100 WHERE id = 1; 
    SAVEPOINT sp1;      -- mark savepoint sp1【50†L665-L673】
    UPDATE accounts SET balance = balance - 50 WHERE id = 2;
    ROLLBACK TO SAVEPOINT sp1;  -- undo second update only【50†L665-L673】
    COMMIT;             -- commit remaining changes
    ```
    - `SAVEPOINT sp1;` sets a named point in the transaction.  
    - `ROLLBACK TO SAVEPOINT sp1;` undoes changes after sp1. Finally `COMMIT;` makes the rest permanent【14†L132-L140】【50†L665-L673】.  
  - *Oracle:* transactions start implicitly; use `COMMIT;` or `ROLLBACK;`. Example:  
    ```sql
    INSERT INTO customers(name) VALUES('Alice');
    SAVEPOINT s0;       -- mark savepoint
    DELETE FROM orders WHERE order_id = 10;
    ROLLBACK TO s0;     -- undo delete, keep insertion【14†L254-L263】
    COMMIT;             -- make insertion permanent【14†L132-L140】
    ```  
    Oracle notes: COMMIT releases locks and ends the transaction【14†L132-L140】; ROLLBACK erases savepoints and ends it【14†L174-L178】. Data definition (DDL) statements often auto-commit before/after execution【14†L162-L170】.  
  - *SQL Server:* use `BEGIN TRANSACTION; ... COMMIT;` or `ROLLBACK;`. Savepoints via `SAVE TRANSACTION name;` and `ROLLBACK TRANSACTION name;`.  
- **Pitfalls and Best Practices:**  
  - **Autocommit Modes:** By default, some systems (MySQL, SQLite) auto-commit each statement; disable it to group multiple statements into a manual transaction.  
  - **Savepoint Overuse:** Frequent savepoints add overhead; use them sparingly for error recovery.  
  - **Long Transactions:** Keeping transactions open too long can lock resources. Commit promptly.  
  - **Error Handling:** Place `ROLLBACK` in exception routines. In Oracle, a failed SQL statement auto-rolls back that statement but not the whole transaction【14†L233-L241】.  
  - **Recovery:** Uncommitted changes are lost on session termination (DB rolls back automatically). Always `COMMIT` before disconnecting【14†L151-L160】.  

## Data Control Language (DCL)  
- **Purpose:** Manage user access and privileges to database objects. Commands typically include:  
  - `GRANT` – give specific permissions or roles to users/roles【20†L738-L746】.  
  - `REVOKE` – remove previously granted permissions or roles【20†L769-L771】.  
  - *(SQL Server also has `DENY` to explicitly refuse permission.)*  
- **Usage:** DCL commands affect authorization, not data. For example:  
  ```sql
  -- MySQL example granting privileges
  GRANT SELECT, INSERT ON sales.* TO 'user1'@'localhost';  -- give user1 select/insert on database 'sales'
  GRANT ALL PRIVILEGES ON employees TO 'hr_role';           -- grant all on employees to role 'hr_role'
  
  -- MySQL example revoking privileges
  REVOKE INSERT ON sales.* FROM 'user1'@'localhost';       -- remove insert privilege
  ```
  In Oracle:  
  ```sql
  GRANT SELECT, UPDATE ON employees TO hr_user;    -- allow hr_user to select/update employees table【20†L738-L746】
  REVOKE UPDATE ON employees FROM hr_user;         -- remove update privilege
  ```  
- **Permissions in GRANT:** DBMS-specific syntax: MySQL requires user@host; Oracle uses username. Both may require “WITH GRANT OPTION” to allow further granting【20†L758-L766】.  
- **Differences TCL vs DCL:** Tables below summarize:  
  | Category | Typical Commands              | Purpose                        | Example Syntax (MySQL / Oracle)                                  |
  |----------|-------------------------------|--------------------------------|---------------------------------------------------------------|
  | **TCL**  | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Control transactions (ACID)    | MySQL: `COMMIT;` / Oracle: `COMMIT;` (end transaction)【14†L132-L140】 |
  | **DCL**  | `GRANT`, `REVOKE`              | Manage access/privileges       | MySQL: `GRANT SELECT ON db.tbl TO 'user'@'host';`【20†L738-L746】<br>Oracle: `GRANT SELECT ON table TO user;` |
- **Best Practices and Security:**  
  - **Principle of Least Privilege:** Grant only needed permissions.  
  - **Roles:** Use roles/groups for easier permission management. MySQL: `GRANT SELECT ON world.* TO 'role_name';` assigns privileges to a role【20†L776-L784】. Oracle: `GRANT role_name TO user;`.  
  - **Revocation:** Always use `REVOKE` to remove outdated privileges; note that Oracle can only revoke privileges granted directly (not those inherited via roles)【22†L69-L77】.  
  - **Transactional Safety:** DCL statements often take effect immediately (some DBs log them). Unlike TCL, privileges changes are auto-committed in many systems.  

## Views  
- **Definition:** A *view* is a virtual table defined by a query. `CREATE VIEW view_name AS SELECT ...` saves the SELECT statement; querying the view runs that SELECT【24†L674-L683】. The view itself stores no data (unless materialized).  
  - *Virtual (Standard) View:* Results are computed at runtime. E.g.,  
    ```sql
    CREATE VIEW active_customers AS
      SELECT id, name FROM customers WHERE status = 'ACTIVE';
    ```
    Selecting from `active_customers` retrieves rows from `customers` where status='ACTIVE' at query time【24†L674-L683】.  
  - *Materialized View:* The query result is stored physically and must be refreshed. Oracle’s `CREATE MATERIALIZED VIEW` creates such an object that caches query results【26†L10-L18】. PostgreSQL and SQL Server (via indexed views) also support this.  
- **Types and Syntax:** SQL dialects differ:  
  - *MySQL:* `CREATE [OR REPLACE] VIEW name AS SELECT ...;`. MySQL supports only virtual views by default (no built-in materialized views outside HeatWave【24†L678-L684】). The view definition is “frozen” at creation: changes to underlying tables’ columns do not automatically alter the view【24†L728-L731】.  
  - *PostgreSQL:* Similar `CREATE VIEW name AS SELECT ...;`. PostgreSQL also supports `CREATE MATERIALIZED VIEW name AS SELECT ...;`, which materializes results at creation or on refresh. Example:  
    ```sql
    CREATE MATERIALIZED VIEW mv_emp_dept AS
      SELECT department_id, COUNT(*) AS num_emp
      FROM employees GROUP BY department_id;
    ```
  - *Oracle:* `CREATE [MATERIALIZED] VIEW ... AS SELECT ...;`. Oracle uses `CREATE MATERIALIZED VIEW` for a stored result set【26†L10-L18】. Materialized views can be refreshed on commit or on demand.  
  - *SQL Server:* Does not have a `CREATE MATERIALIZED VIEW` keyword, but an *indexed view* (materialized) is created by making a unique clustered index on a view. Regular views: `CREATE VIEW v AS SELECT ...;`.  
- **Use Cases:** Views simplify complex queries, enforce security (users see only exposed columns), and provide abstraction. Materialized views speed expensive queries (OLAP) by storing results. Views can also enforce invariants via `WITH CHECK OPTION`.  
- **Performance/Optimizer Effects:**  
  - Virtual views do not speed up queries on their own; the optimizer merges view logic into the query. Materialized/indexed views can dramatically improve performance for repetitive queries because data is precomputed. Oracle’s query rewrite can substitute views transparently.  
  - *Indexed View (SQL Server):* Creating a unique clustered index on a view makes it materialized; thereafter queries can use it as an index【31†L229-L232】. For example, creating an index on a view with aggregations.  
- **Pitfalls and Best Practices:**  
  - **Non-Updatability:** Views that involve joins, aggregations, or are not single-table updates cannot be updated. Attempting to modify them leads to errors.  
  - **Refresh Needs:** Materialized views require refresh (full or incremental). Ensure they are refreshed after underlying data changes if up-to-date data is needed.  
  - **Column Changes:** Underlying table column additions/drops do not propagate to existing views【24†L728-L731】. Drop or recreate the view if schema changes.  
  - **Security:** Use `SQL SECURITY INVOKER/DEFINER` clauses appropriately (MySQL syntax) to control whether view executes with view owner’s or invoker’s privileges【24†L654-L663】. Restrict access by granting permissions on the view, not the base tables.  
  - **Optimizer and Maintenance:** Monitor materialized view refresh times. For large data, prefer on-demand refresh if data changes frequently. Avoid querying a stale view without refresh.  

## Indexes  
- **Definition and Purpose:** An index is a data structure (often a B-tree) that allows fast lookup of rows by key. Primary keys often create clustered indexes (data sorted physically by key). Secondary indexes (nonclustered) speed searches on other columns. Indexes trade off faster reads for slower writes.  
- **Types:**  
  - *B-tree Index:* Standard ordered index (MySQL/InnoDB, Oracle, SQL Server). Good for range and equality queries.  
  - *Hash Index:* Some DBs (MySQL MEMORY engine, PostgreSQL hash indexes) use hash tables for equality lookups.  
  - *Unique Index:* Enforces uniqueness on columns (also backing unique constraints). No duplicate values allowed. The database uses a unique index to enforce a `UNIQUE` constraint【34†L150-L157】. Example:  
    ```sql
    CREATE UNIQUE INDEX ux_email ON users(email);
    -- or in table definition: email VARCHAR(100) UNIQUE;
    ```  
  - *Composite (Multi-Column) Index:* Index on multiple columns (e.g. `(last_name, first_name)`). Order matters: `WHERE last_name=? AND first_name=?` can use it fully. A subset of leftmost columns is indexable.  
  - *Covering Index:* Contains all columns needed by a query, so the query can be satisfied entirely from the index without reading the table【29†L117-L125】【32†L7-L10】. For example, an index on `(last_name, salary, department)` covers `SELECT last_name, salary WHERE department = ?`. Both MySQL and SQL Server documentation define covering indexes similarly【29†L117-L125】【32†L7-L10】.  
  - *Full-Text Index:* Special inverted index for text search (not covering all DBs).  
  - *Filtered/Partial Index:* (SQL Server, PostgreSQL) Index on a subset of rows (e.g. `WHERE status = 'ACTIVE'`).  
  - *Index on Expression:* (PostgreSQL, Oracle 19c, MySQL 8.0+) Index on a computed value (functional index).  
- **Syntax Examples (MySQL/Oracle):**  
  ```sql
  CREATE INDEX idx_emp_lastname ON employees(last_name);   -- simple index
  CREATE UNIQUE INDEX idx_emp_email ON employees(email);  -- unique index
  CREATE INDEX idx_dept_salary ON employees(department, salary);  -- composite index
  ```
  Oracle example:  
  ```sql
  CREATE INDEX idx_dept_mgr ON departments(manager_id);
  ```  
  In SQL Server:  
  ```sql
  CREATE NONCLUSTERED INDEX idx_emp_name ON employees(last_name, first_name);
  ```  
- **Indexed Columns:** Columns frequently used in `WHERE`, `JOIN`, `ORDER BY` should be indexed. Narrow (few columns) and selective indexes are most effective. A high-cardinality column (many distinct values) benefits more. The SQL Server guide advises: *“Create nonclustered indexes on the columns frequently used in predicates and join expressions”*【31†L245-L252】. Avoid adding unnecessary columns to indexes, as each index column increases storage and update cost【31†L245-L252】.  
- **Optimizer Effects:** The query optimizer chooses indexes to accelerate queries. If a query’s WHERE-clause columns match an index key, the engine can do an index seek instead of a full scan. Covering indexes enable index-only plans【29†L117-L125】【32†L1-L9】. However, indexes slow down writes: each INSERT/UPDATE/DELETE may require index maintenance. Over-indexing heavily updated tables degrades performance【46†L1-L4】. SQL Server docs warn: *“A large number of indexes on a table affect the performance of INSERT, UPDATE, DELETE...”*【46†L1-L4】.  
- **Unique Constraints vs Unique Indexes:** In most RDBMS, a `UNIQUE` constraint is enforced via a unique index. As one explanation notes, “under the hood a unique constraint is implemented the same way as a unique index”【34†L150-L157】. Use a unique constraint when the intent is data integrity; use a named unique index if you need index hints or specific naming.  
- **Maintenance and Best Practices:**  
  - **Rebuilding/Defragmentation:** B-tree indexes can become fragmented. Periodic `REBUILD` (SQL Server) or `OPTIMIZE/ANALYZE TABLE` (MySQL) may help. Keep statistics up to date (ANALYZE in MySQL/Postgres) so the optimizer has current data distribution.  
  - **Avoid Over-Indexing:** Each index costs storage and slows writes. Only add indexes that significantly improve query performance. Monitor index usage (e.g. `sys.dm_db_index_usage_stats` in SQL Server) and drop unused ones.  
  - **Covering Index Design:** To create a covering index, include all columns a query needs, including SELECT and WHERE columns. For example, if many queries use `WHERE department=? AND role=?` and `SELECT name, salary`, then `CREATE INDEX idx_dept_role_name_salary ON employees(department, role, name, salary)` makes it covering for those queries【29†L117-L125】.  
  - **Unique Index Tuning:** Unique indexes imply uniqueness; ensure the indexed columns indeed need to be unique, else queries relying on the index may yield empty results or errors.  
  - **Indexed Views (SQL Server):** Consider indexed views for complex aggregations in SQL Server. They act like materialized views backed by an index. The optimizer can use them if `WITH (NOEXPAND)` hint or auto parameterization in enterprise editions.  
  - **Security:** Indexes do not in themselves enforce security beyond unique constraints. However, knowledge of indexed columns can sometimes be inferred through timing attacks; avoid sensitive data in indexes if this is a concern.  

## Triggers  
- **Definition:** A trigger is a stored routine that automatically executes in response to table events (INSERT, UPDATE, DELETE, and in some DBs, DDL or logon). It is created with `CREATE TRIGGER name …`. Triggers can perform checks, audit logging, cascading changes, etc.  
- **Timing (BEFORE vs AFTER):** A trigger can fire *before* or *after* the triggering event.  
  - **BEFORE Trigger:** Executes before the row is modified. Can modify the new row (via `NEW` values) for INSERT/UPDATE. If a BEFORE trigger fails, the row operation is aborted【39†L353-L361】.  
  - **AFTER Trigger:** Executes after the row is modified (committed to statement, but still within the transaction). Can see the final values but cannot alter them. An error in an AFTER trigger causes the entire statement to fail and roll back【39†L361-L369】.  
- **Row-level vs Statement-level:** Most triggers are *per-row* (`FOR EACH ROW`), meaning once per affected row. Some DBs allow *per-statement* triggers (`FOR EACH STATEMENT`), which fire once per SQL statement regardless of affected rows. (MySQL: only row-level triggers exist; Oracle and PostgreSQL: support both; SQL Server: triggers are statement-level by default but `INSERTED`/`DELETED` tables provide row data.)  
- **Syntax Highlights:**  
  - **MySQL Example:**  
    ```sql
    DELIMITER //
    CREATE TRIGGER trg_upd_balance
    BEFORE UPDATE ON accounts
    FOR EACH ROW
    BEGIN
      IF NEW.balance < 0 THEN
        SIGNAL SQLSTATE '45000' 
          SET MESSAGE_TEXT = 'Negative balance not allowed';
      END IF;
    END;//
    DELIMITER ;
    ```
    - `DELIMITER //` is used so that the MySQL client doesn’t prematurely end the `CREATE TRIGGER` at the first `;`. This is necessary because the trigger body contains multiple SQL statements【37†L311-L320】. At the end, `DELIMITER ;` restores the default.  
    - The trigger `trg_upd_balance` fires before an UPDATE on `accounts`. It checks `NEW.balance` (the new value) and raises an error if it’s negative. `SIGNAL SQLSTATE '45000'` raises a user-defined exception.  
    - Without changing the delimiter, MySQL would misinterpret the first `;` as the end of the `CREATE TRIGGER` statement, causing a syntax error【37†L311-L320】.  
  - **Oracle Example:**  
    ```sql
    CREATE OR REPLACE TRIGGER trg_log_update
    AFTER UPDATE ON employees
    FOR EACH ROW
    BEGIN
      INSERT INTO emp_changes(emp_id, change_date)
      VALUES (:OLD.employee_id, SYSDATE);
    END;
    /
    ```  
    - Oracle does not require a `DELIMITER` keyword, but in SQL*Plus the `/` executes the `CREATE TRIGGER` block. `:OLD` and `:NEW` pseudorecords refer to row values. A BEFORE trigger could use `:NEW.column := ...;` to change data before insert/update. In Oracle, unlike MySQL, you refer to `:OLD`/`:NEW` with a colon.  
  - **SQL Server Example:**  
    ```sql
    CREATE TRIGGER trg_emp_audit
    ON employees
    AFTER DELETE
    AS
    BEGIN
      INSERT INTO audit_log(emp_id, action) 
      SELECT deleted.employee_id, 'DELETE' 
      FROM deleted;
    END;
    ```  
    - SQL Server uses `INSERTED` and `DELETED` pseudo-tables instead of `NEW`/`OLD`. The trigger fires after a DELETE; rows to be deleted are in the `deleted` table. SQL Server doesn’t use delimiters; triggers are defined in T-SQL batches.  
- **Trigger Concepts and Flow:**  
  - **NEW and OLD:** In a row-level trigger, `NEW.col` refers to the row’s new value, and `OLD.col` to the old value. For INSERT triggers: only `NEW` is valid. For DELETE: only `OLD`. For UPDATE: both. In a BEFORE trigger (MySQL), you can modify `NEW.col` values【37†L298-L304】; in an AFTER trigger, those values are already final.  
  - **Compound Statements:** Use `BEGIN ... END` (MySQL) or `BEGIN ... END` (Oracle/PLSQL) or `BEGIN ... END` (T-SQL) to include multiple statements. In MySQL, redefining the delimiter is mandatory if the trigger body has more than one statement【37†L311-L320】.  
  - **Trigger Execution Flow:** Illustrated below. When an event occurs, all relevant BEFORE triggers run, then the DML operation is applied, then all AFTER triggers run (for row-level triggers, this sequence repeats per row).  
    ```mermaid
    flowchart TD
      A[Trigger Event Occurs] --> B{BEFORE Triggers?}
      B -->|Yes| C[Execute BEFORE-row triggers]
      B -->|No| D[Skip to Operation]
      C --> D[Perform DML Operation on Row]
      D --> E{AFTER Triggers?}
      E -->|Yes| F[Execute AFTER-row triggers]
      E -->|No| G[Continue]
      F --> G[Finish operation for this row]
    ```  
  - **Error Handling:** An error in a BEFORE trigger aborts that row’s operation. An error in any trigger causes the entire statement to fail and roll back (in transactional tables)【39†L353-L361】【39†L364-L372】. (For non-transactional tables, errors may leave partial changes.)  
  - **Transactions and Triggers:** Triggers execute within the transaction of the statement that caused them. Triggers cannot contain `COMMIT` or `ROLLBACK` (with few exceptions); doing so is disallowed【37†L346-L354】. If the DML statement is rolled back, all trigger effects are rolled back too.  
- **Trigger Recursion and Disabling:**  
  - **Recursion:** A trigger that modifies the same table can recursively fire itself. Many systems prevent infinite recursion by default. In MySQL, a trigger can indirectly invoke itself (through a stored procedure) unless guard clauses are used, but you cannot disable a trigger at runtime – workarounds include using flags or conditions in the trigger logic【42†L148-L157】.  
  - **Disabling Triggers:** Most DBs allow disabling triggers when bulk-loading data or for maintenance. For example, in Oracle:  
    ```sql
    ALTER TRIGGER update_job_history DISABLE;  -- disable a trigger
    ALTER TRIGGER update_job_history ENABLE;   -- re-enable it【48†L177-L184】
    ```
    In SQL Server:  
    ```sql
    DISABLE TRIGGER trg_emp_audit ON employees;  -- turns off the trigger without dropping it【44†L94-L102】
    ```  
    MySQL (community editions) does not provide a simple `ALTER TRIGGER` to disable; you must `DROP TRIGGER` or control logic inside it.  
- **Compound Statements and Delimiters:** MySQL requires changing the statement delimiter when defining triggers with multiple statements. Example without delimiter will fail:  
    ```sql
    CREATE TRIGGER bad_trg 
    BEFORE INSERT ON table1 
    FOR EACH ROW 
    BEGIN 
      SET NEW.id = NEW.id + 1; 
    END;
    ```
    This will cause a syntax error because MySQL sees the first `;` after `BEGIN`. By contrast, with `DELIMITER //` as shown above, the block compiles correctly【37†L311-L320】.  
- **Summary of Trigger Types and Syntax (by DB):** The table below compares key trigger syntax and features:  

  | Aspect             | MySQL                         | Oracle                              | SQL Server                 | PostgreSQL          |
  |--------------------|-------------------------------|-------------------------------------|----------------------------|---------------------|
  | Create Trigger     | `CREATE TRIGGER name`         | `CREATE [OR REPLACE] TRIGGER name`  | `CREATE TRIGGER name ON`   | `CREATE TRIGGER name` |
  | Timing/Events      | BEFORE/AFTER INSERT/UPDATE/DELETE | BEFORE/AFTER/INSTEAD OF, INSERT/UPDATE/DELETE | AFTER/INSTEAD OF INSERT/UPDATE/DELETE | BEFORE/AFTER INSERT/UPDATE/DELETE |
  | Per-Row/Stmt      | Row-level only (`FOR EACH ROW`)【37†L231-L239】 | Both row and statement (`FOR EACH ROW` optional) | Statement-level; row via `INSERTED/DELETED` tables | Both (requires function) |
  | OLD/NEW Syntax    | `OLD.col` / `NEW.col`        | `:OLD.col` / `:NEW.col`           | `deleted.column` / `inserted.column` | `OLD.column` / `NEW.column` |
  | Disable/Enable    | No direct ALTER (drop/recreate) | `ALTER TRIGGER name DISABLE`【48†L177-L184】 | `DISABLE TRIGGER name ON table`【44†L94-L102】 | `ALTER TABLE table DISABLE TRIGGER name` |
  | Delimiter Needed  | Yes for multi-stmt (`DELIMITER`)【37†L311-L320】 | No (`/` to execute in client)        | No (batch separator GO)   | Yes in function (`$$` or quotes) |

  

