
# Sample Tables

## Employees

| Emp_ID | Name | Dept_ID |
|---------|---------|---------|
| 1 | Rahul | 101 |
| 2 | Mohit | 102 |
| 3 | Amit | 103 |
| 4 | Neha | NULL |

## Departments

| Dept_ID | Dept_Name |
|---------|------------|
| 101 | IT |
| 102 | HR |
| 104 | Sales |

---

# 51. What is a JOIN?

## Answer

JOIN ka use multiple tables ke related data ko combine karke retrieve karne ke liye kiya jata hai.

### Example

```sql
SELECT e.Name, d.Dept_Name
FROM Employees e
JOIN Departments d
ON e.Dept_ID = d.Dept_ID;
```

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |
| Mohit | HR |

---

# 52. What are the Different Types of JOINs?

Main types:

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN
5. CROSS JOIN
6. SELF JOIN

---

# 53. What is INNER JOIN?

## Answer

Sirf matching records return karta hai.

### Query

```sql
SELECT *
FROM Employees e
INNER JOIN Departments d
ON e.Dept_ID = d.Dept_ID;
```

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |
| Mohit | HR |

### Visualization

✅ Matching Records Only

---

# 54. What is LEFT JOIN?

## Answer

Left table ke saare records aur right table ke matching records return karta hai.

### Query

```sql
SELECT *
FROM Employees e
LEFT JOIN Departments d
ON e.Dept_ID = d.Dept_ID;
```

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |
| Mohit | HR |
| Amit | NULL |
| Neha | NULL |

### Visualization

✅ Left Table → Complete

✅ Right Table → Only Matches

---

# 55. What is RIGHT JOIN?

## Answer

Right table ke saare records aur left table ke matching records return karta hai.

### Query

```sql
SELECT *
FROM Employees e
RIGHT JOIN Departments d
ON e.Dept_ID = d.Dept_ID;
```

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |
| Mohit | HR |
| NULL | Sales |

### Visualization

✅ Right Table → Complete

✅ Left Table → Only Matches

---

# 56. What is FULL OUTER JOIN?

## Answer

Dono tables ke saare records return karta hai.

Matching ho ya na ho.

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |
| Mohit | HR |
| Amit | NULL |
| Neha | NULL |
| NULL | Sales |

### Visualization

✅ Left Table All Records

✅ Right Table All Records

---

# 57. What is CROSS JOIN?

## Answer

Left table ka har row right table ke har row ke sath combine hota hai.

### Query

```sql
SELECT *
FROM Employees
CROSS JOIN Departments;
```

### Calculation

```
4 Employees × 3 Departments = 12 Rows
```

### Visualization

Rahul → IT

Rahul → HR

Rahul → Sales

Mohit → IT

Mohit → HR

...

---

# 58. What is SELF JOIN?

## Answer

Jab ek table ko usi table ke sath join kiya jata hai.

### Example

Employee aur Manager same table me stored ho.

```sql
SELECT e.Name Employee,
       m.Name Manager
FROM Employees e
JOIN Employees m
ON e.Manager_ID = m.Emp_ID;
```

### Use Case

Employee → Manager Relationship

---

# 59. What is the Difference Between INNER JOIN and OUTER JOIN?

| INNER JOIN | OUTER JOIN |
|------------|------------|
| Sirf matching records | Matching + Non-Matching records |
| Common data return karta hai | Complete data return karta hai |
| Less records return karta hai | More records return karta hai |

### Remember

INNER = Common Data

OUTER = Complete Data

---

# 60. What is the Difference Between LEFT JOIN and RIGHT JOIN?

| LEFT JOIN | RIGHT JOIN |
|------------|------------|
| Left table ke saare records | Right table ke saare records |
| Right side matching records | Left side matching records |
| Left table important | Right table important |

### Remember

LEFT JOIN → Left Complete

RIGHT JOIN → Right Complete

---

# 61. What is the Difference Between JOIN and UNION?

| JOIN | UNION |
|--------|--------|
| Tables ko horizontally combine karta hai | Result sets ko vertically combine karta hai |
| Columns combine hote hain | Rows combine hoti hain |
| Related tables ke liye use hota hai | Similar structure wali queries ke liye use hota hai |

### JOIN

| Name | Department |
|--------|-----------|
| Rahul | IT |

### UNION

| Name |
|--------|
| Rahul |
| Mohit |
| Amit |

---

# 62. What is the Difference Between UNION and UNION ALL?

| UNION | UNION ALL |
|---------|-----------|
| Duplicate records remove karta hai | Duplicate records remove nahi karta |
| Slow hota hai | Faster hota hai |
| Unique result deta hai | Complete result deta hai |

### Example

UNION

```
A
B
```

UNION ALL

```
A
A
B
```

---

# 63. Explain JOIN with a Real-World Example.

## Example

### Employees Table

| Emp_ID | Name | Dept_ID |
|---------|---------|---------|
| 1 | Rahul | 101 |

### Departments Table

| Dept_ID | Dept_Name |
|---------|------------|
| 101 | IT |

### Query

```sql
SELECT e.Name, d.Dept_Name
FROM Employees e
JOIN Departments d
ON e.Dept_ID = d.Dept_ID;
```

### Output

| Name | Dept_Name |
|--------|-----------|
| Rahul | IT |

### Real World

Employee table me sirf Department ID stored hoti hai.

Department ka actual name Departments table me hota hai.

JOIN dono tables ko connect karke complete information deta hai.

---

# 64. How do you Find Unmatched Records Using JOIN?

## Employees without Department

### Query

```sql
SELECT *
FROM Employees e
LEFT JOIN Departments d
ON e.Dept_ID = d.Dept_ID
WHERE d.Dept_ID IS NULL;
```

### Output

| Name |
|--------|
| Amit |
| Neha |

### Logic

LEFT JOIN karo aur NULL records filter karo.

Ye unmatched records return karega.

---

# Quick Revision

- INNER JOIN → Matching Records
- LEFT JOIN → Left All + Matching Right
- RIGHT JOIN → Right All + Matching Left
- FULL OUTER JOIN → All Records
- CROSS JOIN → Every Combination
- SELF JOIN → Same Table Join
- UNION → Combine Rows (Remove Duplicates)
- UNION ALL → Combine Rows (Keep Duplicates)



# Aggregate Functions

## Sample Table: Employees

| Emp_ID | Name | Department | Salary | Bonus |
|---------|---------|------------|---------|---------|
| 1 | Rahul | IT | 50000 | 5000 |
| 2 | Mohit | HR | 40000 | NULL |
| 3 | Amit | IT | 60000 | 3000 |
| 4 | Neha | Sales | 45000 | NULL |
| 5 | Priya | HR | 55000 | 2000 |

---

# 65. What are Aggregate Functions?

## Answer

Aggregate Functions multiple rows par calculation perform karti hain aur **single result** return karti hain.

Ye mostly reports aur data analysis me use hoti hain.

### Common Aggregate Functions

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### Example

```sql
SELECT COUNT(*) FROM Employees;
```

Result:

```
5
```

---

# 66. What is COUNT()?

## Answer

COUNT() table me rows ki total count return karta hai.

### Query

```sql
SELECT COUNT(*) FROM Employees;
```

### Output

```
5
```

### Explanation

Employees table me total 5 records hain.

### Important Point

COUNT() rows count karta hai.

---

# 67. What is SUM()?

## Answer

SUM() kisi numeric column ka total return karta hai.

### Query

```sql
SELECT SUM(Salary)
FROM Employees;
```

### Calculation

```
50000 + 40000 + 60000 + 45000 + 55000
```

### Output

```
250000
```

### Important Point

SUM() sirf numeric values par kaam karta hai.

---

# 68. What is AVG()?

## Answer

AVG() numeric column ki average value return karta hai.

### Query

```sql
SELECT AVG(Salary)
FROM Employees;
```

### Calculation

```
250000 / 5
```

### Output

```
50000
```

### Important Point

AVG() average calculate karta hai.

---

# 69. What is MIN()?

## Answer

MIN() column ki smallest value return karta hai.

### Query

```sql
SELECT MIN(Salary)
FROM Employees;
```

### Output

```
40000
```

### Explanation

Sabse kam salary Mohit ki hai.

### Important Point

MIN() minimum value find karta hai.

---

# 70. What is MAX()?

## Answer

MAX() column ki largest value return karta hai.

### Query

```sql
SELECT MAX(Salary)
FROM Employees;
```

### Output

```
60000
```

### Explanation

Sabse jyada salary Amit ki hai.

### Important Point

MAX() maximum value find karta hai.

---

# 71. What is the Difference Between COUNT(*) and COUNT(column_name)?

## Query

```sql
SELECT COUNT(*) FROM Employees;
```

### Output

```
5
```

---

```sql
SELECT COUNT(Bonus)
FROM Employees;
```

### Output

```
3
```

### Why?

Bonus column me:

| Bonus |
|---------|
| 5000 |
| NULL |
| 3000 |
| NULL |
| 2000 |

COUNT(Bonus) NULL values ko count nahi karta.

---

## Difference

| COUNT(*) | COUNT(column_name) |
|-----------|-----------|
| Sabhi rows count karta hai | Sirf non-NULL values count karta hai |
| NULL ko bhi count karta hai | NULL ko ignore karta hai |
| Total records return karta hai | Column values return karta hai |

### Remember

COUNT(*) = Total Rows

COUNT(Column) = Non-NULL Values

---

# 72. How do Aggregate Functions Handle NULL Values?

## Answer

Most Aggregate Functions NULL values ko ignore karti hain.

### Example Data

| Bonus |
|---------|
| 5000 |
| NULL |
| 3000 |
| NULL |
| 2000 |

---

### SUM()

```sql
SELECT SUM(Bonus)
FROM Employees;
```

Calculation:

```
5000 + 3000 + 2000
```

Output:

```
10000
```

---

### AVG()

```sql
SELECT AVG(Bonus)
FROM Employees;
```

Calculation:

```
10000 / 3
```

Output:

```
3333.33
```

---

### COUNT()

```sql
SELECT COUNT(Bonus)
FROM Employees;
```

Output:

```
3
```

---

## Important Points

- NULL values mostly ignore hoti hain.
- COUNT(column) NULL count nahi karta.
- SUM() NULL ignore karta hai.
- AVG() NULL ignore karta hai.
- MIN() NULL ignore karta hai.
- MAX() NULL ignore karta hai.

---

# Quick Revision

| Function | Purpose |
|-----------|-----------|
| COUNT() | Rows Count |
| SUM() | Total Value |
| AVG() | Average Value |
| MIN() | Smallest Value |
| MAX() | Largest Value |

### NULL Handling

| Function | NULL Values |
|-----------|-----------|
| COUNT(*) | Count Karta Hai |
| COUNT(column) | Ignore Karta Hai |
| SUM() | Ignore Karta Hai |
| AVG() | Ignore Karta Hai |
| MIN() | Ignore Karta Hai |
| MAX() | Ignore Karta Hai |


# Index Questions

## Sample Table: Employees

| Emp_ID | Name | Department | Salary |
|---------|---------|------------|---------|
| 1 | Rahul | IT | 50000 |
| 2 | Mohit | HR | 40000 |
| 3 | Amit | IT | 60000 |
| 4 | Neha | Sales | 45000 |
| 5 | Priya | HR | 55000 |

---

# 73. What is an Index?

## Answer

Index ek special data structure hota hai jo database me data ko jaldi search karne me help karta hai.

Book ke index ki tarah kaam karta hai. Puri table scan karne ki jagah database directly required data tak pahunch jata hai.

### Important Points

- Search speed increase karta hai.
- Query performance improve karta hai.
- Additional storage use karta hai.

---

# 74. Why are Indexes Used?

## Answer

Indexes ka use data retrieval ko fast banane ke liye kiya jata hai.

Without Index:
- Database ko puri table scan karni padti hai.

With Index:
- Database directly matching record tak pahunch jata hai.

### Important Points

- Faster SELECT queries
- Faster Searching
- Faster Sorting (`ORDER BY`)
- Faster Filtering (`WHERE`)

---

# 75. What are the Advantages and Disadvantages of Indexes?

## Advantages

- Query performance improve hoti hai.
- Data searching fast ho jati hai.
- Sorting aur filtering fast hoti hai.
- Joins ki performance improve hoti hai.

## Disadvantages

- Extra storage consume karta hai.
- INSERT, UPDATE, DELETE operations slow ho sakte hain.
- Index maintenance required hoti hai.

### Interview Tip

Indexes Read Operations ko fast karte hain lekin Write Operations ko thoda slow kar sakte hain.

---

# 76. What is the Difference Between Clustered and Non-Clustered Index?

| Clustered Index | Non-Clustered Index |
|-----------------|---------------------|
| Actual data ko sort karta hai | Actual data ko sort nahi karta |
| Data physically ordered hota hai | Separate structure maintain karta hai |
| Table me sirf 1 ho sakta hai | Multiple ho sakte hain |
| Faster retrieval | Slightly slower than Clustered |

### Easy Way to Remember

- Clustered Index = Data ko arrange karta hai.
- Non-Clustered Index = Data ka address store karta hai.

---

# 77. How Does an Index Improve Performance?

## Answer

Without Index database har row ko check karta hai (Full Table Scan).

With Index database direct matching records tak pahunch jata hai.

### Example

Agar table me 10 lakh records hain:

Without Index:
- 10 lakh rows scan ho sakti hain.

With Index:
- Direct required record mil sakta hai.

### Result

- Faster Search
- Faster Filtering
- Faster Sorting
- Better Query Performance

---

# 78. When Should You Avoid Creating Indexes?

## Answer

Har column par Index create nahi karna chahiye.

### Avoid Indexes When:

- Table bahut choti ho.
- Column me bahut kam unique values ho.
- Column frequently update hota ho.
- Bahut zyada INSERT/UPDATE/DELETE operations ho rahe ho.
- Column rarely search conditions me use hota ho.

### Important Points

- Zyada Indexes bhi performance ko affect kar sakte hain.
- Sirf frequently searched columns par Index lagana chahiye.

---

# Quick Revision

| Question | Short Answer |
|-----------|-------------|
| What is Index? | Fast data retrieval ke liye structure |
| Why use Index? | Query speed improve karne ke liye |
| Advantage | Faster SELECT |
| Disadvantage | Slower INSERT/UPDATE/DELETE |
| Clustered Index | Data physically sort karta hai |
| Non-Clustered Index | Separate pointer structure use karta hai |
| Performance Improve Kaise Hoti Hai? | Full Scan avoid karke |
| Kab Avoid Kare? | Small tables aur frequently updated columns par |


# View Questions

## Sample Table: Employees

| Emp_ID | Name | Department | Salary |
|---------|---------|------------|---------|
| 1 | Rahul | IT | 50000 |
| 2 | Mohit | HR | 40000 |
| 3 | Amit | IT | 60000 |

---

# 79. What is a View?

## Answer

View ek **Virtual Table** hoti hai jo ek ya multiple tables ke data par based hoti hai.

View khud data store nahi karti, balki SQL query ka result show karti hai.

### Example

```sql
CREATE VIEW IT_Employees AS
SELECT Name, Salary
FROM Employees
WHERE Department = 'IT';
```

### Important Points

- Virtual Table hoti hai.
- Data physically store nahi karti.
- Query ka result show karti hai.

---

# 80. Why are Views Used?

## Answer

Views ka use complex queries ko simplify karne aur security provide karne ke liye kiya jata hai.

### Benefits

- Complex queries ko easy banati hai.
- Sensitive columns hide kar sakte hain.
- Reusable query provide karti hai.
- Data security improve karti hai.

### Example

User ko sirf Name aur Department dikhana ho, Salary nahi.

View create karke Salary hide kar sakte hain.

---

# 81. What is the Difference Between a View and a Table?

| View | Table |
|--------|--------|
| Virtual Table hoti hai | Actual Table hoti hai |
| Data store nahi karti | Data store karti hai |
| Query par based hoti hai | Physical data rakhti hai |
| Less storage use karti hai | Storage consume karti hai |
| Existing tables se banti hai | Independently exist karti hai |

### Remember

- View = Virtual
- Table = Physical

---

# 82. Can We Update Data Through a View?

## Answer

**Yes**, simple Views ke through data update kiya ja sakta hai.

Lekin kuch complex Views updateable nahi hoti.

### Updateable View

- Single table par based ho.
- Aggregate Functions na ho.
- GROUP BY na ho.

### Non-Updateable View

- JOIN use ho.
- GROUP BY use ho.
- Aggregate Functions use ho.

### Interview Answer

**Yes, data View ke through update kiya ja sakta hai, lekin sirf simple updateable Views me.**

---

# Quick Revision

| Question | Short Answer |
|-----------|-------------|
| What is View? | Virtual Table |
| Why Use View? | Security & Simplicity |
| View vs Table | Virtual vs Physical |
| Can Update Through View? | Yes, Simple Views Only |


# Transaction Questions

# 90. What is a Transaction?

## Answer

Transaction SQL statements ka ek group hota hai jo ek single unit ki tarah execute hota hai.

Ya to sabhi operations successfully complete hote hain ya phir koi bhi nahi hota.

---

# 91. What are ACID Properties?

## Answer

ACID database transactions ki reliability ensure karti hai.

ACID ka full form:

- A → Atomicity
- C → Consistency
- I → Isolation
- D → Durability

---

# 92. What is Atomicity?

## Answer

Atomicity ka matlab hai **All or Nothing**.

Agar transaction ka ek step fail ho jaye to poori transaction rollback ho jati hai.

---

# 93. What is Consistency?

## Answer

Consistency ensure karti hai ki transaction ke baad database valid state me rahe.

Invalid data database me store nahi hona chahiye.

---

# 94. What is Isolation?

## Answer

Isolation ensure karti hai ki multiple transactions ek dusre ko affect na kare.

Har transaction independently execute hoti hai.

---

# 95. What is Durability?

## Answer

Durability ensure karti hai ki COMMIT ke baad data permanently save ho jaye.

System crash hone par bhi data safe rehta hai.

---

# 96. What is COMMIT?

## Answer

COMMIT transaction ke changes ko permanently database me save karta hai.

```sql
COMMIT;
```

---

# 97. What is ROLLBACK?

## Answer

ROLLBACK transaction ke changes ko cancel karke previous state me le jata hai.

```sql
ROLLBACK;
```

---

# 98. What is SAVEPOINT?

## Answer

SAVEPOINT transaction ke andar ek checkpoint create karta hai.

Is point tak rollback kiya ja sakta hai.

```sql
SAVEPOINT sp1;
```

---

# 99. What Happens if a Transaction Fails?

## Answer

Agar transaction fail ho jaye to database ROLLBACK kar deta hai aur saare incomplete changes cancel ho jate hain.

Database previous consistent state me wapas aa jata hai.

---

# Quick Revision

| Term | Meaning |
|--------|----------|
| Transaction | SQL statements ka group |
| Atomicity | All or Nothing |
| Consistency | Valid Data State |
| Isolation | Independent Transactions |
| Durability | Permanent Save |
| COMMIT | Save Changes |
| ROLLBACK | Undo Changes |
| SAVEPOINT | Checkpoint |
| Transaction Failure | Rollback Happens |



# 123. What is Deadlock?

## Answer

Deadlock ek situation hoti hai jahan do ya zyada transactions ek dusre ke resources ka wait kar rahi hoti hain aur koi bhi transaction complete nahi ho pati.

### Example

- Transaction A ne Resource 1 lock kiya.
- Transaction B ne Resource 2 lock kiya.
- Ab A Resource 2 ka wait kar raha hai.
- Aur B Resource 1 ka wait kar raha hai.

Result:

```
A waits for B
B waits for A
```

Dono transactions stuck ho jati hain.

### Remember

**Deadlock = Transactions Waiting for Each Other Forever**

---

# 124. How can Deadlocks be Prevented?

## Answer

Deadlocks ko prevent karne ke common methods:

### 1. Access Resources in Same Order

Sab transactions resources ko same order me access karein.

### 2. Keep Transactions Short

Transactions ko jaldi complete karo.

### 3. Avoid Unnecessary Locks

Jitna zaruri ho utna hi data lock karo.

### 4. Use Proper Indexes

Fast execution deadlock chances ko reduce karti hai.

### Remember

**Short Transactions + Proper Locking = Less Deadlocks**

---

# 126. What is SQL Injection?

## Answer

SQL Injection ek security attack hai jisme attacker malicious SQL code insert karke database ko manipulate karne ki koshish karta hai.

### Unsafe Example

```sql
SELECT *
FROM Users
WHERE username = 'admin'
AND password = '123';
```

Agar input validate na ho to attacker query ko change kar sakta hai.

### Risks

- Unauthorized Access
- Data Theft
- Data Modification
- Data Deletion

### Remember

**SQL Injection = Malicious SQL Code Attack**

---

# 127. How can SQL Injection be Prevented?

## Answer

### 1. Use Parameterized Queries

Sabse recommended method.

### 2. Validate User Input

Invalid characters aur unwanted input ko block karo.

### 3. Use Prepared Statements

Query aur data ko separate rakho.

### 4. Apply Least Privilege

Users ko sirf required permissions do.

### 5. Avoid Dynamic SQL

Jitna possible ho dynamic queries avoid karo.

### Remember

**Parameterized Queries = Best Protection Against SQL Injection**

---

# 128. What is Pagination in SQL?

## Answer

Pagination large result set ko chhote-chhote pages me divide karne ki technique hai.

Isse ek baar me limited records hi display hote hain.

### Example

Page Size = 10

```
Page 1 → Records 1-10
Page 2 → Records 11-20
Page 3 → Records 21-30
```

### Query

```sql
SELECT *
FROM Employees
LIMIT 10 OFFSET 20;
```

### Benefits

- Faster Data Loading
- Better User Experience
- Reduced Memory Usage

### Remember

**Pagination = Data ko Pages me Display Karna**

---

# Quick Revision

| Term | Meaning |
|---------|---------|
| Deadlock | Transactions waiting for each other |
| Deadlock Prevention | Proper locking & short transactions |
| SQL Injection | Malicious SQL attack |
| SQL Injection Prevention | Parameterized Queries |
| Pagination | Data ko pages me divide karna |


# Sample Table: Employees

| Emp_ID | Name | Salary |
|---------|---------|---------|
| 1 | Rahul | 50000 |
| 2 | Mohit | 60000 |
| 3 | Amit | 50000 |
| 4 | Neha | 70000 |
| 5 | Priya | 60000 |

---

# 130. How do you Find Duplicate Records in a Table?

## Answer

Duplicate records find karne ke liye `GROUP BY` aur `HAVING` use kiya jata hai.

### Query

```sql
SELECT Salary, COUNT(*)
FROM Employees
GROUP BY Salary
HAVING COUNT(*) > 1;
```

### Output

| Salary | Count |
|---------|---------|
| 50000 | 2 |
| 60000 | 2 |

### Remember

**GROUP BY + HAVING COUNT(*) > 1**

---

# 131. How do you Delete Duplicate Records?

## Answer

ROW_NUMBER() ka use karke duplicate records delete kar sakte hain.

### Query

```sql
WITH CTE AS
(
    SELECT *,
           ROW_NUMBER() OVER(
           PARTITION BY Salary
           ORDER BY Emp_ID) AS rn
    FROM Employees
)
DELETE FROM CTE
WHERE rn > 1;
```

### Logic

- First record rakho.
- Duplicate records delete karo.

### Remember

**ROW_NUMBER() + DELETE**

---

# 132. How do you Find the Second Highest Salary?

## Query

```sql
SELECT MAX(Salary)
FROM Employees
WHERE Salary <
(
    SELECT MAX(Salary)
    FROM Employees
);
```

### Output

```
60000
```

### Remember

**MAX() below Highest Salary**

---

# 133. How do you Find the Nth Highest Salary?

## Example: 3rd Highest Salary

```sql
SELECT Salary
FROM
(
    SELECT Salary,
           DENSE_RANK() OVER(
           ORDER BY Salary DESC) AS rnk
    FROM Employees
) t
WHERE rnk = 3;
```

### Logic

- DENSE_RANK() ranking assign karta hai.
- Required rank fetch kar lo.

### Remember

**DENSE_RANK() is the most common interview answer.**

---

# 134. How do you Retrieve the Last Record from a Table?

## Query

```sql
SELECT *
FROM Employees
ORDER BY Emp_ID DESC
LIMIT 1;
```

### Output

| Emp_ID | Name | Salary |
|---------|---------|---------|
| 5 | Priya | 60000 |

### Logic

Highest ID ko fetch karo.

### Remember

**ORDER BY DESC + LIMIT 1**

---

# Quick Revision

| Question | Common Solution |
|-----------|----------------|
| Find Duplicates | GROUP BY + HAVING |
| Delete Duplicates | ROW_NUMBER() |
| Second Highest Salary | MAX() + Subquery |
| Nth Highest Salary | DENSE_RANK() |
| Last Record | ORDER BY DESC + LIMIT 1 |


# 136. What is the Difference Between EXISTS and IN?

| EXISTS | IN |
|----------|----------|
| Subquery ke result ki existence check karta hai | Multiple values se compare karta hai |
| First match milte hi stop ho jata hai | Saari values check karta hai |
| Large data par generally faster hota hai | Small data ke liye suitable hai |
| TRUE/FALSE return karta hai | Values match karta hai |

### Remember

- **EXISTS = Check if Record Exists**
- **IN = Match Multiple Values**

---

# 137. What is the Difference Between DELETE and TRUNCATE?

| DELETE | TRUNCATE |
|----------|----------|
| Specific rows delete kar sakta hai | Saare rows delete karta hai |
| WHERE clause use kar sakte hain | WHERE clause use nahi kar sakte |
| Slow hota hai | Faster hota hai |
| Row-by-row delete karta hai | Complete table data ek sath remove karta hai |
| Rollback possible hota hai | DBMS dependent |

### Remember

- **DELETE = Selected Rows**
- **TRUNCATE = All Rows**

---

# 138. What is the Difference Between UNION and UNION ALL?

| UNION | UNION ALL |
|----------|----------|
| Duplicate records remove karta hai | Duplicate records remove nahi karta |
| Slow hota hai | Faster hota hai |
| Unique result return karta hai | Complete result return karta hai |

### Example

### UNION

```
A
B
```

### UNION ALL

```
A
A
B
```

### Remember

- **UNION = Unique Records**
- **UNION ALL = All Records**

---

# 139. What is the Difference Between RANK() and DENSE_RANK()?

| RANK() | DENSE_RANK() |
|----------|----------|
| Same rank milne par next rank skip ho jata hai | Same rank milne par next rank skip nahi hota |
| Ranking me gap aata hai | Ranking me gap nahi aata |

### Example

| Salary | RANK | DENSE_RANK |
|---------|---------|------------|
| 70000 | 1 | 1 |
| 60000 | 2 | 2 |
| 60000 | 2 | 2 |
| 50000 | 4 | 3 |

### Remember

- **RANK() = Gap Allowed**
- **DENSE_RANK() = No Gap**

---

# 140. What is the Difference Between ROW_NUMBER() and RANK()?

| ROW_NUMBER() | RANK() |
|-------------|---------|
| Har row ko unique number deta hai | Same values ko same rank deta hai |
| Duplicate values par bhi unique numbering hoti hai | Duplicate values par same rank hota hai |
| Rank skip nahi hota | Rank skip ho sakta hai |

### Example

| Salary | ROW_NUMBER | RANK |
|---------|------------|------|
| 70000 | 1 | 1 |
| 60000 | 2 | 2 |
| 60000 | 3 | 2 |
| 50000 | 4 | 4 |

### Remember

- **ROW_NUMBER() = Unique Number**
- **RANK() = Same Rank for Same Values**

---

# Quick Revision

| Question | Short Answer |
|-----------|-------------|
| EXISTS vs IN | Exists Check vs Value Match |
| DELETE vs TRUNCATE | Selected Rows vs All Rows |
| UNION vs UNION ALL | Remove Duplicates vs Keep Duplicates |
| RANK vs DENSE_RANK | Gap vs No Gap |
| ROW_NUMBER vs RANK | Unique Number vs Same Rank |
