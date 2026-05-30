# 🔥 SQL Database Level Commands 

### 🔹 1️⃣ CREATE DATABASE

```sql
CREATE DATABASE database_name;

CREATE DATABASE IF NOT EXISTS database_name;
```

### 🔹 2️⃣ DROP DATABASE
```sql

DROP DATABASE database_name;

DROP DATABASE IF EXISTS database_name;
```

### 🔹 3️⃣ USE DATABASE
```sql
USE database_name;
```

### 🔹 4️⃣ SHOW DATABASES
```sql
Show Database
```

### Show Tables
```sql
Show Tables
```

# CREATE TABLE & Data Insert

### 🟢 1️⃣ CREATE TABLE

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    age INT,
    department VARCHAR(50)
);
```

### 🟢 2️⃣ INSERT INTO

#### A. INSERT INTO — Single Row

```sql
INSERT INTO students (id, name, age, department)
VALUES (1, 'Rohan', 20, 'IT');

YA

INSERT INTO students VALUES (1, 'Rohan', 20, 'IT');
```

#### B. INSERT INTO — Multiple Rows
```sql
INSERT INTO students (id, name, age, department)
VALUES 
(2, 'Neha', 22, 'HR'),
(3, 'Aman', 21, 'Finance'),
(4, 'Anita', 23, 'IT');

YA

INSERT INTO students VALUES 
(2, 'Neha', 22, 'HR'),
(3, 'Aman', 21, 'Finance'),
(4, 'Anita', 23, 'IT');
```

#### C. INSERT INTO — Using SELEC
```sql
INSERT INTO new_students (id, name, age, department)
SELECT id, name, age, department
FROM students
WHERE department = 'IT';
```

# 🔥 SQL Constraints — Full Detailed Notes

---

## ❓ Constraints Kya Hote Hain?

**Constraints** SQL me **rules hote hain jo table ke columns me data integrity maintain karte hain**.  
- Ye ensure karte hain ki **table me valid aur consistent data hi enter ho**  
- Mostly **CREATE TABLE ya ALTER TABLE** ke sath use hote hain  

> Simple words: **Constraints = Data validation rules at database level**

---

## 🔹 Types of Constraints in SQL

| Constraint | Purpose | Syntax Example |
|------------|--------|----------------|
| **NOT NULL** | Column me **NULL value allow nahi** hoti | `name VARCHAR(50) NOT NULL` |
| **UNIQUE** | Column me **duplicate values nahi** ho sakti | `email VARCHAR(100) UNIQUE` |
| **PRIMARY KEY** | Column(s) ko **unique + not null** banata hai, table ka main identifier | `id INT PRIMARY KEY` |
| **FOREIGN KEY** | Column ko **dusre table ke primary key se link** karta hai | `department_id INT, FOREIGN KEY(department_id) REFERENCES department(id)` |
| **CHECK** | Column ki value **specific condition follow** kare | `age INT CHECK(age >= 18)` |
| **DEFAULT** | Column me **default value** assign karta hai agar user value na de | `status VARCHAR(10) DEFAULT 'active'` |

---

## 🔹 Examples — Constraints Use

### Table: Employees
```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT CHECK(age >= 18),
    department_id INT,
    status VARCHAR(10) DEFAULT 'active',
    FOREIGN KEY (department_id) REFERENCES departments(dept_id)
);


## 🔹 ALTER TABLE — Add Constraint to Existing Table

### 1️⃣ Add NOT NULL

MODIFY COLUMN name VARCHAR(50) NOT NULL;

### 2️⃣ Add UNIQUE

ADD CONSTRAINT unique_email UNIQUE(email);

### 3️⃣ Add FOREIGN KEY

ADD CONSTRAINT fk_dept FOREIGN KEY(department_id) REFERENCES departments(dept_id);

### 4️⃣ Add CHECK

ADD CONSTRAINT chk_age CHECK(age >= 18);

### 🔹 Drop Constraint

DROP CONSTRAINT unique_email;

# 
🔥 SQL ALTER TABLE — Full Detailed Notes

---

## ❓ ALTER TABLE Kya Hota Hai?

**ALTER TABLE** command ka use **existing table ko modify** karne ke liye hota hai.  
- Isse **table me columns add, modify, delete ya rename** kiye ja sakte hain.  
- Ye **DDL (Data Definition Language)** ka part hai.  

> Simple words: **ALTER TABLE = Existing table ka structure change karna**

---

## 🔹 ALTER TABLE Ke Common Uses

1. Add Column → Naya column add karna  
2. Drop Column → Column delete karna  
3. Modify Column → Column ka datatype ya size change karna  
4. Rename Column → Column ka naam change karna  
5. Add Constraint → Table me constraint add karna  
6. Drop Constraint → Table me existing constraint remove karna  

---

## 🔹 Syntax

### 1️⃣ Add Column
```sql
ALTER TABLE table_name
ADD column_name datatype [constraints];
```

### 2️⃣ Drop Column
```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

### 3️⃣ Modify / Change Column
```sql
ALTER TABLE table_name
MODIFY COLUMN column_name new_datatype [constraints];
```

### 4️⃣ Rename Column
```sql
ALTER TABLE table_name
RENAME COLUMN old_name TO new_name;
```

### 5️⃣ Add Constraint
```sql
ALTER TABLE table_name
ADD CONSTRAINT constraint_name constraint_type(column_name);
```

### 6️⃣ Drop Constraint
```sql
ALTER TABLE table_name
DROP CONSTRAINT constraint_name;
```

# CHEAT SHEET OF SQL COMMAND'S

# 🔥 Ultimate SQL Interview Cheat Sheet 📘💯

---

## 1️⃣ Database Basics

| Topic | Explanation |
|-------|------------|
| Database | Organized collection of data |
| SQL | Structured Query Language to manage RDBMS |
| NoSQL | Non-relational, schema-less DB |
| RDBMS | Relational DBMS (tables, relations, primary keys) |

---

## 2️⃣ Database Level Commands

| Command | Purpose | Example |
|---------|--------|---------|
| CREATE DATABASE | Create new DB | `CREATE DATABASE school;` |
| CREATE DATABASE IF NOT EXISTS | Create if not exists | `CREATE DATABASE IF NOT EXISTS school;` |
| DROP DATABASE | Delete DB | `DROP DATABASE school;` |
| DROP DATABASE IF EXISTS | Safe delete | `DROP DATABASE IF EXISTS school;` |
| USE DATABASE | Select DB | `USE school;` |
| SHOW DATABASES | List all DBs | `SHOW DATABASES;` |
| ALTER DATABASE | Modify DB (charset, collation) | `ALTER DATABASE school CHARACTER SET utf8mb4;` |

---

## 3️⃣ Table Level Commands

| Command | Purpose | Example |
|---------|--------|---------|
| CREATE TABLE | Create table | `CREATE TABLE students(id INT PRIMARY KEY, name VARCHAR(50));` |
| CREATE TABLE IF NOT EXISTS | Safe create | `CREATE TABLE IF NOT EXISTS students(...);` |
| ALTER TABLE | Modify table structure | `ALTER TABLE students ADD dept VARCHAR(50);` |
| DROP TABLE | Delete table | `DROP TABLE students;` |
| TRUNCATE TABLE | Delete all rows but keep table | `TRUNCATE TABLE students;` |

---

## 4️⃣ Data Insert Commands

| Type | Syntax | Example |
|------|--------|---------|
| Single Row | `INSERT INTO table(columns) VALUES(...);` | `INSERT INTO students (id,name) VALUES (1,'Rohan');` |
| Multiple Rows | `INSERT INTO table VALUES (...),(...),(...);` | `INSERT INTO students VALUES (2,'Neha'),(3,'Aman');` |
| Insert Using SELECT | `INSERT INTO table(columns) SELECT ... FROM ...;` | `INSERT INTO new_students SELECT * FROM students WHERE age>20;` |

---

## 5️⃣ Constraints

| Constraint | Purpose | Example |
|-----------|--------|---------|
| NOT NULL | No NULL | `name VARCHAR(50) NOT NULL` |
| UNIQUE | No duplicates | `email VARCHAR(100) UNIQUE` |
| PRIMARY KEY | Unique + Not Null | `id INT PRIMARY KEY` |
| FOREIGN KEY | Reference other table | `FOREIGN KEY(dept_id) REFERENCES department(id)` |
| CHECK | Conditional value | `age INT CHECK(age>=18)` |
| DEFAULT | Default value | `status VARCHAR(10) DEFAULT 'active'` |

---

## 6️⃣ CRUD Operations

| Operation | Syntax | Example |
|-----------|--------|---------|
| SELECT | Retrieve data | `SELECT * FROM students;` |
| INSERT | Add data | `INSERT INTO students VALUES (1,'Rohan');` |
| UPDATE | Modify data | `UPDATE students SET name='Aman' WHERE id=1;` |
| DELETE | Remove data | `DELETE FROM students WHERE id=1;` |

---

## 7️⃣ Joins

| Join Type | Description | Example |
|-----------|------------|---------|
| INNER JOIN | Only matching rows | `SELECT * FROM a INNER JOIN b ON a.id=b.id;` |
| LEFT JOIN | All left + matching right | `SELECT * FROM a LEFT JOIN b ON a.id=b.id;` |
| RIGHT JOIN | All right + matching left | `SELECT * FROM a RIGHT JOIN b ON a.id=b.id;` |
| FULL JOIN | All rows both tables | `SELECT * FROM a FULL OUTER JOIN b ON a.id=b.id;` |
| SELF JOIN | Table with itself | `SELECT a.name, b.name FROM employees a, employees b WHERE a.manager_id=b.id;` |

---

## 8️⃣ Subqueries

| Type | Example |
|------|---------|
| Simple Subquery | `SELECT * FROM employees WHERE dept_id=(SELECT id FROM dept WHERE name='IT');` |
| Correlated | `SELECT * FROM e1 WHERE salary>(SELECT AVG(salary) FROM employees e2 WHERE e1.dept_id=e2.dept_id);` |

---

## 9️⃣ Functions

| Type | Example |
|------|---------|
| Aggregate | `SUM(salary), AVG(salary), COUNT(*), MAX(salary), MIN(salary)` |
| Scalar | `UPPER(name), LOWER(name), LENGTH(name), ROUND(salary)` |
| Date | `CURDATE(), NOW(), DATE_ADD(NOW(), INTERVAL 5 DAY), DATEDIFF('2025-12-31','2025-12-01')` |
| User Defined | `CREATE FUNCTION GetBonus(salary DECIMAL) RETURNS DECIMAL BEGIN RETURN salary*0.10; END;` |

---

## 🔟 Views

| Feature | Example |
|---------|---------|
| Virtual table (stored query) | `CREATE VIEW IT_Employees AS SELECT name,salary FROM employees WHERE dept='IT';` |
| Update possible? | Yes, if simple view |
| Advantages | Security, reuse query, simplify complex queries |

---

## 1️⃣1️⃣ Triggers

| Event | Example |
|-------|---------|
| BEFORE INSERT | `CREATE TRIGGER trg BEFORE INSERT ON employees FOR EACH ROW SET NEW.salary=10000;` |
| AFTER INSERT | `CREATE TRIGGER trg AFTER INSERT ON employees FOR EACH ROW INSERT INTO log(emp_id,action) VALUES(NEW.emp_id,'INSERT');` |
| BEFORE/AFTER UPDATE/DELETE | Same syntax, event changes |

---

## 1️⃣2️⃣ Indexing

| Type | Example |
|------|---------|
| PRIMARY KEY | Auto indexed | `id INT PRIMARY KEY` |
| UNIQUE | `CREATE UNIQUE INDEX idx_email ON employees(email);` |
| Composite | `CREATE INDEX idx_name_salary ON employees(name,salary);` |
| FULLTEXT | Text search | `CREATE FULLTEXT INDEX idx_desc ON products(description);` |
| Clustered / Non-clustered | Depends on DBMS |

---

## 1️⃣3️⃣ Normalization

| NF | Rule | Example |
|----|------|---------|
| 1NF | Atomic values, no repeating groups | Split multi-value columns |
| 2NF | 1NF + no partial dependency | Composite key dependent columns correct |
| 3NF | 2NF + no transitive dependency | Separate dept table from employee |
| BCNF | Strong 3NF | Every determinant is candidate key |
| 4NF | Remove multi-valued dependency | Employee skills & projects separate tables |
| 5NF | Remove join dependency | Advanced normalization |
| 6NF | Temporal dependency | Data warehousing / historical |

---

## 1️⃣4️⃣ TRUNCATE vs DROP

| Feature | TRUNCATE | DROP |
|---------|----------|------|
| Deletes data | Yes | Yes |
| Deletes structure | No | Yes |
| Rollback | Sometimes | Usually No |
| Performance | Fast | Slightly slower |
| Auto-increment reset | Yes | Table gone → counter gone |

---

### 🔹 Quick Memory Trick
- **Database Level:** CREATE, DROP, USE, SHOW, ALTER  
- **Table Level:** CREATE TABLE, ALTER TABLE, DROP TABLE, TRUNCATE TABLE  
- **CRUD:** INSERT, SELECT, UPDATE, DELETE  
- **Constraints:** PRIMARY, FOREIGN, UNIQUE, NOT NULL, CHECK, DEFAULT  
- **Others:** Joins, Functions, Views, Triggers, Indexing, Normalization  

---

### 🔥 One-Line Cheat Summary
> **SQL = CREATE / ALTER / DROP database → CREATE / ALTER / DROP table → INSERT / UPDATE / DELETE / SELECT → Constraints & Joins → Views / Functions / Triggers / Indexing → Normalize Data**




```python

```
