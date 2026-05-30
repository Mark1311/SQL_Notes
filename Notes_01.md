## ❓ Database kya hota hai? — Detailed Notes

### 🔷 Definition
**Database** ek aisa system hota hai jisme data ko **store, manage, organize, aur access** kiya jata hai.  
Simple language me — **Database ek digital data storage system** hota hai jahan data hamesha safe aur structured form me rakha jata hai.

---

### 🔷 Real Life Example
- School me students ka record — name, class, roll no, address
- Hospital me patient records
- Amazon / Flipkart me product details
- WhatsApp me chats ka backup storage

Ye saara data database me store hota hai, taki jab chahe retrieve kiya ja sake.

---

### 🔷 Database Kyun Zaroori Hai?
| Reason | Explanation |
|--------|-------------|
| Data ko safe rakhna | Lost hone ka risk kam hota |
| Data ko organize karna | Table / row / column ke form me store |
| Search fast banana | Queries ke through instant result |
| Multiple users support | Bahut saare users ek sath access kar sakte |
| Data security | Permissions aur authorization provide karta |

---

### 🔷 Database Ka Basic Structure
Database ke andar **tables** hote hain.

| Table | Rows | Columns |
|-------|------|---------|
| Ek database ke andar multiple tables | Records | Fields |

Example → students Table:

| id | name | age | city |
|----|------|-----|------|
| 1 | Rohan | 22 | Delhi |
| 2 | Neha | 21 | Mumbai |

---

### 🔷 Database Ke Types
| Type | Explanation | Example |
|------|-------------|---------|
| **Relational Database** | Data tables me store hota | MySQL, PostgreSQL, Oracle |
| **Non-Relational Database** | Data JSON / documents / key-value form me | MongoDB, Firebase |
| **Cloud Database** | Cloud pe store | AWS RDS, Google Cloud SQL |
| **Distributed Database** | Multiple locations pr stored | Apache Cassandra |

---

### 🔷 Database Aur SQL Ka Relation
- **Database** = jahan data store hota hai  
- **SQL** = database ko control karne ki language  

➡️ Database me data present hota hai  
➡️ SQL commands ka use karke hum data ko access ya modify karte hain

---

### 📌 Final Conclusion
Database ek **digital storage system** hai jahan data ko **securely aur structured way me** store kiya jata hai, aur SQL ka use karke us data ko **manage, search, update, delete** kiya jata hai.



## ❓ SQL kya hota hai? — Full Detailed Notes 

### 🔷 Definition
**SQL (Structured Query Language)** ek standard language hai jo **relational database** ke saath interact karne ke liye use hoti hai.  
Iske through hum database me stored data ko **insert, read, update, delete aur manage** kar sakte hain.

---

### 🔷 SQL Kis Kaam Aata Hai?
SQL ka use databases me data ko control karne ke liye hota hai:

| Task | SQL Command |
|------|-------------|
| Data add karna | `INSERT` |
| Data read / fetch karna | `SELECT` |
| Data update karna | `UPDATE` |
| Data delete karna | `DELETE` |
| Table create karna | `CREATE TABLE` |
| Table delete karna | `DROP TABLE` |
| Permissions dena | `GRANT` |
| Permissions hatana | `REVOKE` |

---

### 🔷 SQL Kyun Important Hai?
- Bada data easily manage hota hai
- Fast searching & filtering provide karta hai
- Data safe & secure hota hai
- Business, apps, websites sab me use hota hai
- Relational database ke liye standard language hai

---

### 🔷 SQL Ka Basic Syntax Example
```sql
SELECT name, age FROM students WHERE age > 18;


# 🔷 SQL Commands Categories

| Category | Full Form                    | Use                                |
| -------- | ---------------------------- | ---------------------------------- |
| DDL      | Data Definition Language     | Database structure create / modify |
| DML      | Data Manipulation Language   | Data add / change / remove         |
| DQL      | Data Query Language          | Data fetch                         |
| TCL      | Transaction Control Language | Transactions handle                |
| DCL      | Data Control Language        | Permissions / Authorization        |


## 🔥 SQL vs NoSQL — Difference Table Format

| Feature / Point | SQL | NoSQL |
|-----------------|-----|-------|
| Full Form | Structured Query Language | Not Only SQL |
| Database Type | Relational Database | Non-Relational Database |
| Data Storage Format | Tables (rows & columns) | JSON, Key-Value, Documents, Graph, Wide-Column, etc. |
| Schema | Fixed schema (predefined structure) | Dynamic schema (flexible structure) |
| Data Handling | Structured data | Unstructured, semi-structured & structured data |
| Relationship Support | Supports complex relationships (JOIN) | Usually no relationship |
| Query Language | SQL queries | No fixed query language (varies by DB) |
| Scalability | Vertical scaling (single server upgrade) | Horizontal scaling (multiple servers add) |
| Performance | Relational complex data me slow ho sakta | Large & real-time data me fast |
| Transaction Model | ACID (high accuracy & consistency) | BASE (high performance & availability) |
| Best Use Case | Banking, ERP, finance, HR systems | Social media, real-time apps, IoT, gaming |
| Data Volume | Medium to high volume | Very high / big data |
| Flexibility | Low (structure predefined) | High (structure change allowed) |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server, SQLite | MongoDB, Firebase, Cassandra, DynamoDB, CouchDB |
| Ideal For | Structured & relational data | Fast-changing & large-scale application data |
| Drawback | Scaling expensive & slow | Lack of strong consistency in some cases |

---

## 🔥 DBMS vs RDBMS — Most Detailed Notes
---

## 🟦 1) DBMS (Database Management System) — Detailed
### 🔹 Definition
DBMS ek aisa software hai jo **database me data ko store, organize, manage, update, retrieve aur delete** karne ke liye use hota hai.  
Ye data ko **file-based system** ya **tables** me store karta hai, lekin **tables ke beech relationship maintain nahi karta**.

### 🔹 DBMS Ki Working
- Data **alagalag files / tables** me store hota
- Data repetition (duplicate data) ka problem hota
- Data consistency maintain karna difficult hota

### 🔹 DBMS Features
| Feature | Explanation |
|--------|-------------|
| Data Storage | File system / simple tables |
| Relationship | ❌ No relationship support |
| Security | Basic / low |
| Normalization | Mostly ❌ |
| Transaction Support | Limited |
| Suitable For | Chhote applications / single user |

### 🔥 DBMS Examples
MS Access, FoxPro, dBase, XML Database

---

## 🟥 2) RDBMS (Relational Database Management System) — Detailed
### 🔹 Definition
RDBMS ek **advanced DBMS** hai jisme data **tables** me store hota hai aur tables **Primary Key & Foreign Key** ke through **ek dusre se related** hote hain.

### 🔹 RDBMS Ki Working
- Data **rows & columns** ke form me hota
- Tables ke beech **relationships** maintain hoti
- **Normalization** se duplicate data reduce hota
- **ACID transactions** se data accuracy high hoti

### 🔹 RDBMS Features
| Feature | Explanation |
|--------|-------------|
| Data Storage | Tables (rows & columns) |
| Relationship | ✔ JOIN ke through |
| Security | High (User roles & access control) |
| Normalization | ✔ Yes |
| Transaction Support | ✔ Full ACID support |
| Suitable For | Multi-user / large applications |

### 🔥 RDBMS Examples
MySQL, PostgreSQL, Oracle, SQL Server, MariaDB

---

## 🟩 3) DBMS vs RDBMS — Difference Table (Detailed)

| Feature / Point | DBMS | RDBMS |
|-----------------|------|-------|
| Full Form | Database Management System | Relational Database Management System |
| Data Storage Format | Files / simple tables | Tables with **rows + columns** |
| Relationship Between Data | ❌ No | ✔ Yes (Primary–Foreign Key) |
| Normalization | ❌ Rarely | ✔ Always supported |
| Duplicate Data | High | Very low |
| Security | Basic | Advanced & role-based |
| Transaction Model | Limited | Full **ACID support** |
| Query Language | Basic / not mandatory | SQL must |
| Data Volume | Small | Large & complex data |
| Performance | Low (duplicate + no rules) | High (optimized + normalized) |
| Integrity | Low | High (constraints) |
| Distributed Database Support | ❌ | ✔ Supported |
| Multi-user Support | Limited | High concurrency |
| Backup & Recovery | Manual | Automatic + advanced |
| Examples | MS Access, FoxPro | MySQL, PostgreSQL, Oracle, SQL Server |

---


## 🔑 Keys in SQL — Detailed Notes

### ❓ Keys kya hoti hain?
**Keys** SQL me special fields (columns) hote hain jo database tables me **data ko uniquely identify, connect aur secure** rakhne ke liye use kiye jate hain.  
Keys data duplication ko rokne, accuracy maintain karne, aur tables ke beech **relationship** banane me help karti hain.

---

## 🔥 Keys Ka Purpose
| Purpose | Explanation |
|--------|-------------|
| Uniquely identify record | Duplicate records ko avoid karna |
| Data consistency | Data sahi aur accurate rahe |
| Relationship maintain | Primary key & Foreign key ke through |
| Searching fast | Indexing improve hoti |

---

## 🟦 Types of Keys in SQL (Very Important)

| Key Type | Definition | Example |
|----------|-------------|---------|
| **Primary Key** | Table me har record ko uniquely identify karti hai | `student_id` |
| **Foreign Key** | Ek table ko dusre table se relate karti hai | `student_id` in Marks table |
| **Candidate Key** | All possible keys jo primary key ban sakti hain | `email`, `roll_no` |
| **Composite Key** | 2 ya zyada columns milkar ek unique key banaye | `course_id + student_id` |
| **Unique Key** | Unique value store karta but null allowed | `email` |
| **Super Key** | Ek ya zyada columns ka combination jo unique identify kare | `roll_no + phone_no` |
| **Alternate Key** | Jo candidate key primary key na bani ho | `email` (if roll_no selected as PK) |
| **Surrogate Key** | Artificial/system generated key | Auto Increment ID |

---


## 🔥 Primary Key vs Foreign Key 

---

### 🔷 Primary Key Kya Hoti Hai?
Primary Key table me **har record ko uniquely identify** karne ke liye use hoti hai.  
Is key ke column me **duplicate aur NULL** values allowed nahi hoti.

📌 Har table me **sirf ek** primary key hoti hai.

---

### 🔷 Foreign Key Kya Hoti Hai?
Foreign Key **do tables ke beech relationship banati hai**.  
Ye ek table ki primary key ko **dusre table me reference** karti hai.

📌 Ek table me **multiple foreign keys** ho sakti hain.

---

## 🟩 Difference Between Primary Key and Foreign Key (Table Format)

| Feature / Point | Primary Key | Foreign Key |
|-----------------|-------------|-------------|
| Purpose | Record ko uniquely identify karna | Do tables ke beech relationship banana |
| Uniqueness | Always unique | Duplicate allowed |
| NULL Values | ❌ Not allowed | ✔ Allowed |
| Table Requirement | Har table me 1 primary key | Zero, one, ya multiple foreign key |
| Location | Same table me hoti hai | Dusre table ki primary key ka reference |
| Data Dependency | Kisi par depend nahi | Primary key par depend karta |
| Automatically Creates | Clustered index | Relationship |
| Ensures | Entity integrity | Referential integrity |
| Example Column | student_id | student_id (Marks table me as foreign key) |

---

## 🟦 Example — Easy to Understand

### Students Table
| student_id (PK) | name |
|------------------|------|
| 101 | Rohan |
| 102 | Neha |

🔹 `student_id` yaha **Primary Key** hai → Unique values.

### Marks Table
| mark_id | student_id (FK) | marks |
|---------|------------------|-------|
| 1 | 101 | 86 |
| 2 | 102 | 91 |

🔹 Marks table me `student_id` **Foreign Key** hai  
Jo Students table ke `student_id` ko reference karti hai.

---

## 🟨 Code Example

```sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  name VARCHAR(50)
);

CREATE TABLE marks (
  mark_id INT,
  student_id INT,
  marks INT,
  FOREIGN KEY (student_id) REFERENCES students(student_id)
);


# 🔥 SQL JOINS — Full Detailed Notes 

---

## ❓ Join kya hota hai?
**JOIN** SQL me do ya zyada tables ka data **common column ke basis** par combine (merge) karne ke liye use hota hai.  
JOIN ka main purpose hai ki **related data multiple tables se ek saath fetch** kiya ja sake.

---

## 🟦 Example Tables (Common for all Joins)

### 👤 Students Table
| student_id | name |
|------------|------|
| 101 | Rohan |
| 102 | Neha |
| 103 | Aman |
| 104 | Priya |

### 📝 Marks Table
| student_id | marks |
|------------|--------|
| 101 | 86 |
| 102 | 91 |
| 104 | 77 |
| 105 | 60 |

> Note: `103` student ka marks nahi hai  
> `105` ID marks table me hai but student table me nahi

---

## 🔥 1) LEFT JOIN
Left table ke sare records + right table ke matching records return karta hai.  
Agar match nahi mila to **NULL** show hota hai.

```sql
SELECT s.student_id, s.name, m.marks
FROM Students s
LEFT JOIN Marks m
ON s.student_id = m.student_id;
```

## 🔥 2) RIGHT JOIN

Right table ke sare records + left table ke matching records return karta hai.
Agar match nahi mila to NULL show hota hai.

```sql
SELECT s.student_id, s.name, m.marks
FROM Students s
RIGHT JOIN Marks m
ON s.student_id = m.student_id;
```

### 🔥 3) FULL JOIN (FULL OUTER JOIN)

Left + Right dono table ke sare records return karta hai.
Match na hone par NULL return hota hai.

```sql
SELECT s.student_id, s.name, m.marks
FROM Students s
FULL JOIN Marks m
ON s.student_id = m.student_id;
```

## 🔥 4) SELF JOIN

Table ka apne aap se hi join hota hai — ek hi table ko 2 alag tables ki tarah treat kiya jata hai.

📌 Mostly hierarchy, manager–employee relation ke liye use hota hai.

| emp_id | emp_name | manager_id |
| ------ | -------- | ---------- |
| 1      | Rahul    | NULL       |
| 2      | Amit     | 1          |
| 3      | Neeraj   | 1          |
| 4      | Pooja    | 2          |

```sql
SELECT e1.emp_name AS employee, e2.emp_name AS manager
FROM Employees e1
LEFT JOIN Employees e2
ON e1.manager_id = e2.emp_id;
```

## 🔥 5) LEFT EXCLUSIVE JOIN (LEFT ANTI JOIN)

Left table ke sirf un records ko return karega jinka right table me match nahi hai.

```sql
SELECT s.*
FROM Students s
LEFT JOIN Marks m
ON s.student_id = m.student_id
WHERE m.student_id IS NULL;
```

## 🔥 6) RIGHT EXCLUSIVE JOIN (RIGHT ANTI JOIN)

Right table ke sirf un records ko return karega jinka left table me match nahi hai.

```sql
SELECT m.*
FROM Marks m
LEFT JOIN Students s
ON s.student_id = m.student_id
WHERE s.student_id IS NULL;
```


| Join Type            | Return Data                       |
| -------------------- | --------------------------------- |
| LEFT JOIN            | Left table + matching from right  |
| RIGHT JOIN           | Right table + matching from left  |
| FULL JOIN            | All records from both tables      |
| SELF JOIN            | Table joined with itself          |
| LEFT EXCLUSIVE JOIN  | Only unmatched records from left  |
| RIGHT EXCLUSIVE JOIN | Only unmatched records from right |


# 🔥 SQL Subquery

---

## ❓ Subquery Kya Hota Hai?

**Subquery** (ya **Inner Query / Nested Query**) SQL me ek **query ke andar likhi gayi query** hoti hai.  
Iska use **ek query ka result dusri query me input ke form me** lene ke liye hota hai.

➡ Simple words me: **Query ke andar Query = Subquery**

---

## 📌 Subquery Ka Purpose
- Ek table ka result dusre query me use karna
- Comparison ke liye data fetch karna
- Conditional searching karna
- Complex queries ko simple form me likhna

---

## 🧠 Subquery Ka Structure
```sql
SELECT columns
FROM table
WHERE column OPERATOR (SELECT column FROM another_table);


# 🔥 SQL Ke 5 Types & Unke Andar Aane Wali Queries — With Examples

---

## 🟢 1️⃣ DDL — Data Definition Language
➡ DDL ka use **database / table structure ko create–modify–delete** karne ke liye hota hai.

| Command | Meaning | Example |
|---------|---------|---------|
| CREATE | Naya database/table banana | `CREATE TABLE students (id INT, name VARCHAR(50));` |
| ALTER | Table structure change karna | `ALTER TABLE students ADD age INT;` |
| DROP | Table/database ko delete karna | `DROP TABLE students;` |
| TRUNCATE | Table ke saare records delete (structure same) | `TRUNCATE TABLE students;` |
| RENAME | Table ka naam change | `RENAME TABLE students TO learners;` |

---

## 🔵 2️⃣ DML — Data Manipulation Language
➡ DML ka use **table ke andar data add/update/delete** karne ke liye hota hai.

| Command | Meaning | Example |
|---------|---------|---------|
| INSERT | Data insert karna | `INSERT INTO students VALUES (1, 'Rohan', 20);` |
| UPDATE | Data modify karna | `UPDATE students SET age = 21 WHERE id = 1;` |
| DELETE | Data delete karna | `DELETE FROM students WHERE id = 1;` |

---

## 🟡 3️⃣ DQL — Data Query Language
➡ DQL ka use **database se data fetch / read** karne ke liye hota hai.

| Command | Meaning | Example |
|---------|---------|---------|
| SELECT | Data read / retrieve | `SELECT name, age FROM students WHERE age > 18;` |

📌 NOTE: **SELECT ek hi DQL command hota hai**.

---

## 🔴 4️⃣ TCL — Transaction Control Language
➡ TCL ka use **transactions ko control karne (save/cancel) ke liye** hota hai.

| Command | Meaning | Example |
|---------|---------|---------|
| COMMIT | Final save changes | `COMMIT;` |
| ROLLBACK | Cancel transaction (undo) | `ROLLBACK;` |
| SAVEPOINT | Temporary rollback point create | `SAVEPOINT step1;` |
| RELEASE SAVEPOINT | Savepoint remove | `RELEASE SAVEPOINT step1;` |

Example (full TCL flow):
```sql
UPDATE students SET age = 25 WHERE id = 2;
SAVEPOINT A;
UPDATE students SET age = 30 WHERE id = 3;
ROLLBACK TO A;
COMMIT;
```

## 🟣 5️⃣ DCL — Data Control Language

➡ DCL ka use user ko permissions dene & wapas lene ke liye hota hai.

| Command | Meaning               | Example                                      |
| ------- | --------------------- | -------------------------------------------- |
| GRANT   | Permission dena       | `GRANT SELECT, INSERT ON students TO user1;` |
| REVOKE  | Permission wapas lena | `REVOKE INSERT ON students FROM user1;`      |

DDL – Structure  
DML – Data change  
DQL – Data fetch  
TCL – Transaction control  
DCL – Security control
# 🔥 SQL HAVING Clause 

---

## ❓ HAVING Kya Hota Hai?

**HAVING clause** SQL me tab use hota hai jab **hum GROUP BY ke baad group ki values par condition lagana chahte hain**.

➡ Simple words me:  
`WHERE` → Rows par condition  
`HAVING` → Groups par condition

---

## 📌 HAVING Kab Use Karte Hain?

| WHERE | HAVING |
|-------|--------|
| Individual records/rows par filter | Grouped results par filter |
| Aggregation functions ke saath allowed nahi | Aggregation functions ke saath use hota hai |
| GROUP BY se pehle | GROUP BY ke baad |

---

## 💡 Syntax
```sql
SELECT column1, AGG_FUNC(column2)
FROM table
GROUP BY column1
HAVING condition;

SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 50000;


# 🔥 SQL Views 

---

## ❓ View Kya Hota Hai?

**View** SQL me ek **virtual table** hota hai jo **ek ya zyada tables ke result se create** kiya jata hai.  

➡ View me **actual data store nahi hota**, sirf query ka result hota hai.  

> Simple words me: **View = Saved Query Result**  

---

## 📌 View Kab Use Karte Hain?
- Complex queries ko **simplify** karne ke liye
- Sensitive data ko **hide** karne ke liye
- Reusable query create karne ke liye
- Multiple tables ko **single table ki tarah** dikhane ke liye

---

## 💡 Syntax

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;


## 🔥 Example 1 — Basic View

| emp_id | name  | department | salary |
| ------ | ----- | ---------- | ------ |
| 1      | Rohan | IT         | 50000  |
| 2      | Neha  | HR         | 45000  |
| 3      | Aman  | IT         | 55000  |

```sql
CREATE VIEW IT_Employees AS
SELECT name, salary
FROM employees
WHERE department = 'IT';

SELECT * FROM IT_Employees;

`OUTPUT`

| name  | salary |
| ----- | ------ |
| Rohan | 50000  |
| Aman  | 55000  |


**View** ek **virtual table** hai jo **ek ya zyada base tables ke data ka result** show karta hai.  
- **Actual data view me store nahi hota**  
- View me **query ka result** hota hai  
- Base table ka data **dynamic** hota hai → agar table update hoga to view ka result bhi automatically update ho jata hai  


# 🔥 SQL Functions 
---

## ❓ Functions Kya Hote Hain?

**SQL Functions** predefined ya user-defined routines hote hain jo **input lete hain, process karte hain aur output return karte hain**.  
- Functions ko queries me use karke **calculations, data transformation, aggregation** easily kar sakte hain.  
- Function hamesha **ek value return karta hai**.

> Simple words: **Function = Input → Process → Output**

---

## 🔹 SQL Functions Ki Types

### 1️⃣ **Aggregate Functions**  
➡ Multiple rows ke data ko **summarize / calculate** karte hain.

| Function | Meaning | Example |
|----------|--------|---------|
| `SUM()` | Total sum of values | `SELECT SUM(salary) FROM employees;` |
| `AVG()` | Average value | `SELECT AVG(salary) FROM employees;` |
| `COUNT()` | Row count | `SELECT COUNT(*) FROM employees;` |
| `MAX()` | Maximum value | `SELECT MAX(salary) FROM employees;` |
| `MIN()` | Minimum value | `SELECT MIN(salary) FROM employees;` |

---

### 2️⃣ **Scalar Functions**  
➡ Single value return karte hain, row-wise apply hote hain.

| Function | Meaning | Example |
|----------|---------|---------|
| `UPPER()` | Text ko uppercase me convert | `SELECT UPPER(name) FROM employees;` |
| `LOWER()` | Text ko lowercase me convert | `SELECT LOWER(name) FROM employees;` |
| `LENGTH()` | String length return | `SELECT LENGTH(name) FROM employees;` |
| `ROUND()` | Number round | `SELECT ROUND(salary, 0) FROM employees;` |
| `NOW()` | Current date-time return | `SELECT NOW();` |

---

### 3️⃣ **Date Functions**  
➡ Dates aur time ke sath kaam karte hain.

| Function | Meaning | Example |
|----------|--------|---------|
| `CURDATE()` | Current date | `SELECT CURDATE();` |
| `DATE_ADD()` | Date me add karna | `SELECT DATE_ADD(NOW(), INTERVAL 5 DAY);` |
| `DATEDIFF()` | Date difference | `SELECT DATEDIFF('2025-12-31', '2025-12-01');` |
| `YEAR()` | Year extract | `SELECT YEAR(NOW());` |

---

### 4️⃣ **User-Defined Functions (UDF)**  
➡ Custom function jo **user khud create karta hai**.

```sql
CREATE FUNCTION GetBonus(salary DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN salary * 0.10;
END;


# 🔥 SQL Triggers — Full Detailed Notes

---

## ❓ Trigger Kya Hota Hai?

**Trigger** ek special type ka **stored procedure** hai jo automatically **database me kisi event ke hone par execute** hota hai.  
- Event → INSERT, UPDATE, DELETE  
- Trigger ka main purpose hai **automatic action / data validation / auditing**  

> Simple words: **Trigger = Automatic action on table event**

---

## 🔹 Trigger Kab Use Karte Hain?
- Data insert/update/delete hone par **automatic rules apply** karna  
- Audit trail maintain karna (who changed data, kab changed)  
- Complex validation rules enforce karna  
- Related table me automatic changes karna  

---

## 🔹 Trigger Types

| Type | Description |
|------|------------|
| BEFORE INSERT | Table me data insert hone se pehle trigger run hota hai |
| AFTER INSERT | Data insert hone ke baad trigger run hota hai |
| BEFORE UPDATE | Data update hone se pehle trigger run hota hai |
| AFTER UPDATE | Data update hone ke baad trigger run hota hai |
| BEFORE DELETE | Data delete hone se pehle trigger run hota hai |
| AFTER DELETE | Data delete hone ke baad trigger run hota hai |

---

## 🔹 Syntax (MySQL Example)

```sql
CREATE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE
ON table_name
FOR EACH ROW
BEGIN
    -- SQL statements
END;


# 🔥 SQL Indexing — Full Detailed Notes

---

## ❓ Index Kya Hota Hai?

**Index** ek special database structure hai jo **table ke column(s) ki values ko fast search ke liye store karta hai**.  
- Index data ko **sort aur organize** karta hai  
- Large table me query **speed ko bahut improve** karta hai  
- Index **actual table data ko change nahi karta**, sirf reference store karta hai  

> Simple words: **Index = Table ke column ka shortcut for faster search**

---

## 🔹 Index Kab Use Karte Hain?
- Large tables me **search fast karne ke liye**  
- WHERE, JOIN, ORDER BY clauses me performance improve karne ke liye  
- Duplicate value prevent karne ke liye (Unique Index)  

---

## 🔹 Types of Indexes

| Type | Description | Example |
|------|------------|---------|
| **Primary Key Index** | Primary key column automatically indexed | `PRIMARY KEY (id)` |
| **Unique Index** | Column values unique ho, duplicate allowed nahi | `CREATE UNIQUE INDEX idx_email ON employees(email);` |
| **Composite Index** | Multiple columns ka index | `CREATE INDEX idx_name_salary ON employees(name, salary);` |
| **Full-text Index** | Text searching ke liye | `CREATE FULLTEXT INDEX idx_desc ON products(description);` |
| **Clustered Index** | Table ka data physically sorted | Primary key in some DBs |
| **Non-clustered Index** | Data alag structure me store hota hai, table separate | Default in most DBs |

---

## 🔹 Syntax

### 1️⃣ Single Column Index
```sql
CREATE INDEX idx_name ON employees(name);
```
### 2️⃣ Unique Index
```sql
CREATE UNIQUE INDEX idx_email ON employees(email);
```
### 3️⃣ Composite Index
```sql
    CREATE INDEX idx_name_salary ON employees(name, salary);
```
### 4️⃣ Drop Index
```sql
    DROP INDEX idx_name ON employees;
```

# 🔥 SQL Normalization — Full Detailed Notes

---

## ❓ Normalization Kya Hota Hai?

**Normalization** ek process hai jo **database design me data redundancy aur inconsistency ko reduce** karta hai.  
- Data ko logically divide karke **related tables me store** kiya jata hai  
- Tables ko optimize karna taaki **storage efficient ho aur anomalies na aaye**  

> Simple words: **Normalization = Database ko smartly organize karna**

---

## 🔹 Normalization Kab Use Karte Hain?
- Duplicate data avoid karne ke liye  
- Data consistency maintain karne ke liye  
- Update, Delete, Insert anomalies avoid karne ke liye  
- Database performance improve karne ke liye  

---

## 🔹 Types / Normal Forms

| Normal Form | Description | Condition / Rule | Example |
|------------|------------|-----------------|---------|
| **1NF (First Normal Form)** | Atomic data, no repeating groups | Table me **each column me single value** | Instead of multiple phone numbers in one column, create separate rows or table |
| **2NF (Second Normal Form)** | No partial dependency | Table must be **1NF + all non-key columns depend on full primary key** | For composite key (student_id + course_id), marks depend on both, not partial |
| **3NF (Third Normal Form)** | No transitive dependency | Table must be 2NF + **non-key column should not depend on other non-key column** | Instead of storing dept_name in employee table, store dept_id and create separate department table |
| **BCNF (Boyce-Codd Normal Form)** | Stronger 3NF | Every determinant is a candidate key | Advanced 3NF correction |
| **4NF (Fourth Normal Form)** | Multi-valued dependency remove | Table should not have two or more independent multi-valued facts | Employee with multiple skills and multiple projects → separate tables |
| **5NF (Fifth Normal Form)** | Join dependency remove | Table broken into smaller tables to remove redundancy while preserving data | Very advanced normalization |
| **6NF (Sixth Normal Form)** | Temporal / time-based dependency | Rarely used, mainly in data warehousing | Historical tracking |

---

## 🔹 Normalization Example

### Initial Table: Students
| student_id | student_name | course1 | course2 |
|------------|-------------|---------|---------|
| 101        | Rohan       | Math    | Physics |
| 102        | Neha        | Math    | Chemistry |

- Problem: Repeating groups (course1, course2) → **violation of 1NF**

### 1NF Table
| student_id | student_name | course  |
|------------|-------------|---------|
| 101        | Rohan       | Math    |
| 101        | Rohan       | Physics |
| 102        | Neha        | Math    |
| 102        | Neha        | Chemistry |

### 2NF / 3NF Example
- Create separate **Course Table** to remove redundancy
**Courses Table**
| course_id | course_name |
|-----------|------------|
| 1         | Math       |
| 2         | Physics    |
| 3         | Chemistry  |

**Student-Course Table**
| student_id | course_id |
|------------|-----------|
| 101        | 1         |
| 101        | 2         |
| 102        | 1         |
| 102        | 3         |

---

## 🔹 Advantages of Normalization
- Reduces data redundancy  
- Improves data consistency & integrity  
- Easy maintenance & updates  
- Query performance can improve for certain operations  

---

## 🔹 Disadvantages of Normalization
- Multiple tables → complex joins  
- Read performance may reduce for very large queries  
- Over-normalization → database design complicated  

---

### 🔥 One-Line Recall
> **Normalization = Database ko smartly organize karna to remove redundancy, maintain consistency and avoid anomalies**  



# 🔥 SQL TRUNCATE TABLE vs DROP TABLE — Difference

---

## ❓ Overview

**TRUNCATE TABLE** aur **DROP TABLE** dono commands table ko affect karte hain, lekin **purpose aur behavior alag** hai.

---

## 🔹 TRUNCATE TABLE

**Purpose:** Table ke **saare rows delete** karne ke liye, **structure preserve** karte hue  

**Syntax:**
```sql
TRUNCATE TABLE table_name;
```

## 🔹 DROP TABLE

**Purpose:** Table ko completely delete karne ke liye (structure + data)
```sql
DROP TABLE table_name;
```

 **`TRUNCATE = Delete all rows (keep table), DROP = Delete table + rows + structure`**



```python

```
