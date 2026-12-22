
# BDA Syntax Cheatsheet (TD2 & TD3)

## 1. Advanced SQL (TD2)

### Joins
```sql
-- Inner Join
SELECT a.col, b.col
FROM TableA a
INNER JOIN TableB b ON a.fk = b.pk;

-- Left Outer Join (keeps unmatched rows from TableA)
SELECT a.col, b.col
FROM TableA a
LEFT JOIN TableB b ON a.fk = b.pk;

-- Self-Join
SELECT e.col AS item, m.col AS parent
FROM TableA e
LEFT JOIN TableA m ON e.parent_id = m.pk;
```

### Subqueries
```sql
-- Scalar Subquery
SELECT col FROM TableA
WHERE num_col > (SELECT AVG(num_col) FROM TableA);

-- IN Subquery
SELECT col FROM TableA
WHERE pk IN (SELECT fk FROM TableB);

-- EXISTS Subquery
SELECT col FROM TableA a
WHERE EXISTS (SELECT 1 FROM TableB b WHERE b.fk = a.pk);
```

### Aggregation & Window Functions
```sql
-- GROUP BY & HAVING
SELECT group_col, COUNT(*), AVG(num_col)
FROM TableA
WHERE condition
GROUP BY group_col
HAVING COUNT(*) > 2;

-- Window Function (RANK)
SELECT col, group_col, num_col,
       RANK() OVER (PARTITION BY group_col ORDER BY num_col DESC) AS rnk
FROM TableA;
```

### Views
```sql
CREATE OR REPLACE VIEW view_name AS
SELECT ...;
```

---

## 2. PL/SQL & Transactions (TD2)

### Anonymous Block & Exceptions
```sql
DECLARE
  v_var TableA.col%TYPE;
BEGIN
  SELECT col INTO v_var FROM TableA WHERE pk = val;
  DBMS_OUTPUT.PUT_LINE('Output: ' || v_var);
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    DBMS_OUTPUT.PUT_LINE('Not found');
END;
/
```

### Checking `UPDATE` / `DELETE` Affected Rows
> [!warning] Exam Trap
> `NO_DATA_FOUND` is **only** triggered by `SELECT ... INTO`. For `UPDATE` or `DELETE`, check `SQL%ROWCOUNT`.

```sql
BEGIN
  UPDATE TableA SET col = val WHERE pk = id;
  IF SQL%ROWCOUNT = 0 THEN
    DBMS_OUTPUT.PUT_LINE('No rows updated');
  END IF;
END;
/
```

### Functions & Procedures
```sql
-- Function (must return a value)
CREATE OR REPLACE FUNCTION func_name(p_in TYPE) RETURN TYPE IS
BEGIN
  IF condition THEN
    RETURN val1;
  ELSE
    RETURN val2;
  END IF;
END;
/

-- Call Function
SELECT func_name(col) FROM TableA;

-- Procedure
CREATE OR REPLACE PROCEDURE proc_name(p1 TYPE, p2 TYPE) IS
BEGIN
  UPDATE TableA SET col = col + p2 WHERE pk = p1;
END;
/

-- Call Procedure
EXEC proc_name(val1, val2);
-- Or inside a block:
BEGIN proc_name(val1, val2); END;
/
```

### Triggers
```sql
CREATE OR REPLACE TRIGGER trg_name
BEFORE INSERT OR UPDATE OF col ON TableA
FOR EACH ROW
BEGIN
  IF :NEW.col < min_val THEN
    RAISE_APPLICATION_ERROR(-20001, 'Error message');
  END IF;
END;
/
-- Row references: :NEW.col (INSERT/UPDATE), :OLD.col (UPDATE/DELETE)
```

> [!tip] Transaction Behavior
> When a trigger raises an error (`RAISE_APPLICATION_ERROR`), **only the failing statement** is rolled back. Prior valid statements in the same transaction remain pending until `COMMIT`.

### Transactions
```sql
SAVEPOINT sp_name;
ROLLBACK TO SAVEPOINT sp_name;
COMMIT;
```

---

## 3. Object Database: ODL & OQL (TD3 — Ex. 1 & 2)

### ODL (Object Definition Language)
```odl
-- Base Class with Struct and Collection
class SuperClass (extent plural_name key id_attr) {
  attribute long id_attr;
  attribute string str_attr;
  attribute struct StructName { type field1; type field2; } struct_attr;
  attribute list<type> list_attr;
};

-- Inheritance & Bidirectional Relationships
class SubClass extends SuperClass (extent sub_plural_name) {
  attribute string sub_attr;
  relationship set<OtherClass> rel_name inverse OtherClass::inv_rel;
};

class OtherClass (extent other_plural key other_pk) {
  attribute string other_pk;
  relationship SubClass inv_rel inverse SubClass::rel_name;
};
```

### OQL (Object Query Language)
```oql
-- Struct navigation (dot notation)
SELECT x.str_attr
FROM x IN extent_name
WHERE x.struct_attr.field = "value";

-- Collection / Relationship traversal
SELECT DISTINCT y.attr
FROM x IN extent_name, y IN x.rel_set
WHERE x.attr = "value";

-- Aggregation on a collection (no GROUP BY needed)
SELECT x.str_attr, COUNT(x.rel_set)
FROM x IN extent_name;

-- Empty collection check
SELECT x.str_attr
FROM x IN extent_name
WHERE COUNT(x.rel_set) = 0;
-- Alternative:
WHERE NOT EXISTS(x.rel_set);
```