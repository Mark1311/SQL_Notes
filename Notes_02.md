# SQL Interview Questions (Table Format)

| Question | Answer |
|----------|----------|
| **What is a Schema?** | Schema database ka logical structure hota hai jo tables, views, indexes, procedures aur other database objects ko organize karta hai. Ek schema database ko proper structure aur organization provide karta hai. |
| **What is a Primary Key?** | Primary Key ek column ya columns ka combination hota hai jo table ke har record ko uniquely identify karta hai. Primary Key kabhi bhi NULL ya duplicate value allow nahi karti. |
| **What is a Foreign Key?** | Foreign Key ek column ya columns ka combination hota hai jo kisi dusri table ki Primary Key ko refer karta hai. Iska use tables ke beech relationship establish karne ke liye kiya jata hai. |
| **What is the difference between Primary Key and Foreign Key?** | Primary Key table ke record ko uniquely identify karti hai, jabki Foreign Key dusri table ki Primary Key ko refer karke dono tables ke beech relationship create karti hai. Primary Key duplicate aur NULL values allow nahi karti, jabki Foreign Key duplicate values allow kar sakti hai aur NULL bhi ho sakti hai (database design par depend karta hai). |
| **What is a Unique Key?** | Unique Key ek constraint hai jo ensure karta hai ki column ki sabhi values unique ho. Ye duplicate values allow nahi karti, lekin generally ek NULL value allow kar sakti hai (database system par depend karta hai). |
| **What is the difference between Primary Key and Unique Key?** | Primary Key record ko uniquely identify karti hai aur NULL values allow nahi karti. Unique Key bhi unique values ensure karti hai, lekin generally ek NULL value allow kar sakti hai. Ek table me sirf ek Primary Key ho sakti hai, jabki multiple Unique Keys ho sakti hain. |

# Quick Comparison Table

| Feature | Primary Key | Foreign Key | Unique Key |
|----------|------------|------------|------------|
| Purpose | Record ko uniquely identify karna | Tables ke beech relationship create karna | Unique values maintain karna |
| Duplicate Values | Not Allowed | Allowed | Not Allowed |
| NULL Values | Not Allowed | Allowed (generally) | Allowed (generally one NULL) |
| Count Per Table | Sirf 1 | Multiple | Multiple |
| Uniquely Identifies Record | Yes | No | Yes |
| References Another Table | No | Yes | No |

# What is a Composite Key?

## Answer
Composite Key do ya do se adhik columns ka combination hota hai jo milkar table ke har record ko uniquely identify karta hai.

Jab ek single column record ko uniquely identify nahi kar pata, tab Composite Key ka use kiya jata hai.

## Example

Student_Course Table

| Student_ID | Course_ID |
|------------|-----------|
| 101 | C001 |
| 101 | C002 |
| 102 | C001 |

Yahan `Student_ID + Course_ID` milkar Composite Key banate hain.

## Important Points

- Composite Key multiple columns se milkar banti hai.
- Duplicate records ko prevent karti hai.
- Ek single column unique na ho to use ki jati hai.
- Isme do ya do se adhik columns ho sakte hain.

---

# What is a Candidate Key?

## Answer

Candidate Key wo column ya columns ka set hota hai jo table ke har record ko uniquely identify kar sakta hai.

Ek table me multiple Candidate Keys ho sakti hain, jinme se kisi ek ko Primary Key select kiya jata hai.

## Example

Employee Table

| Emp_ID | Email | Name |
|---------|---------|---------|
| 101 | rahul@gmail.com | Rahul |
| 102 | mohit@gmail.com | Mohit |

Yahan:
- `Emp_ID` Candidate Key hai.
- `Email` bhi Candidate Key hai.

Dono unique hain aur record ko identify kar sakte hain.

## Important Points

- Candidate Key unique honi chahiye.
- NULL values allow nahi hoti.
- Ek table me multiple Candidate Keys ho sakti hain.
- Inme se ek Primary Key banti hai.

---

#  What is a Super Key?

## Answer

Super Key ek column ya columns ka set hota hai jo table ke har record ko uniquely identify karta hai.

Isme Candidate Key ke sath extra columns bhi ho sakte hain.

## Example

Employee Table

| Emp_ID | Email | Name |
|---------|---------|---------|
| 101 | rahul@gmail.com | Rahul |

Possible Super Keys:

- Emp_ID
- Email
- Emp_ID + Name
- Email + Name
- Emp_ID + Email + Name

Ye sab record ko uniquely identify kar sakte hain, isliye ye Super Keys hain.

## Important Points

- Har Candidate Key ek Super Key hoti hai.
- Har Super Key Candidate Key nahi hoti.
- Super Key me unnecessary columns ho sakte hain.
- Record ko uniquely identify karna iska main purpose hai.

---

# What is a Surrogate Key?

## Answer

Surrogate Key ek artificial (system-generated) key hoti hai jiska business data se koi direct relation nahi hota.

Ye generally Auto Increment Number ya UUID hoti hai aur record ko uniquely identify karne ke liye use ki jati hai.

## Example

Employee Table

| ID | Name |
|----|------|
| 1 | Rahul |
| 2 | Mohit |
| 3 | Amit |

Yahan `ID` Surrogate Key hai.

## Important Points

- System-generated hoti hai.
- Business meaning nahi hota.
- Mostly Auto Increment ya UUID use hota hai.
- Record ko uniquely identify karti hai.
- Database performance aur management ko improve karti hai.

# 17. What is the Difference Between NULL and 0?

## Answer

`NULL` aur `0` dono alag concepts hain.

- **NULL** ka matlab hai value unknown, missing ya available nahi hai.
- **0** ek actual numeric value hai jo zero ko represent karti hai.

Simple words me:

- **NULL** = Value exist nahi karti ya uske baare me information available nahi hai.
- **0** = Value exist karti hai aur uski value zero hai.

## Key Differences

| NULL | 0 |
|--------|--------|
| Unknown ya missing value ko represent karta hai | Actual numeric value ko represent karta hai |
| Value available nahi hoti | Value available hoti hai |
| Arithmetic operations me special handling required hoti hai | Normal number ki tarah behave karta hai |
| `NULL = NULL` bhi TRUE nahi hota | `0 = 0` TRUE hota hai |
| Check karne ke liye `IS NULL` use hota hai | Check karne ke liye `= 0` use hota hai |

## Important Points

- NULL aur 0 same nahi hote.
- NULL missing ya unknown data ko represent karta hai.
- 0 ek valid numeric value hai.
- NULL ko compare karne ke liye `IS NULL` ya `IS NOT NULL` use kiya jata hai.
- `= NULL` use nahi karna chahiye.

## Interview Tip

**NULL = Missing/Unknown Value**

**0 = Actual Numeric Value**


# 18. What is the Difference Between DELETE, TRUNCATE, and DROP?

## DELETE

- Selected rows ko delete karta hai.
- `WHERE` clause use kar sakte hain.
- Table structure delete nahi hoti.
- Rollback possible hai.

## TRUNCATE

- Table ke saare records delete karta hai.
- `WHERE` clause use nahi kar sakte.
- Table structure delete nahi hoti.
- Fast hota hai.

## DROP

- Puri table ko delete karta hai.
- Data aur structure dono remove ho jate hain.
- Table dobara access nahi ki ja sakti.

## Interview Tip

- **DELETE = Rows Delete**
- **TRUNCATE = All Rows Delete**
- **DROP = Table Delete**

---


# 19. What is the Difference Between WHERE and HAVING?

## WHERE

- Records ko filter karta hai.
- `GROUP BY` se pehle execute hota hai.
- Aggregate Functions ke sath directly use nahi hota.

## HAVING

- Groups ko filter karta hai.
- `GROUP BY` ke baad execute hota hai.
- Aggregate Functions ke sath use hota hai.

## Interview Tip

- **WHERE = Rows Filter**
- **HAVING = Groups Filter**

---


# 20. What is the Difference Between CHAR and VARCHAR?

## CHAR

- Fixed-length data type hai.
- Defined size hamesha occupy karta hai.
- Fast access provide karta hai.

## VARCHAR

- Variable-length data type hai.
- Sirf actual data ke according space leta hai.
- Storage efficient hota hai.

## Interview Tip

- **CHAR = Fixed Length**
- **VARCHAR = Variable Length**

---


# 21. What is the Difference Between VARCHAR and TEXT?

## VARCHAR

- Variable-length string store karta hai.
- Length limit define karni padti hai.
- Short aur medium text ke liye use hota hai.

## TEXT

- Large amount of text store karne ke liye use hota hai.
- Length limit specify karne ki zarurat nahi hoti.
- Long descriptions, comments, articles ke liye use hota hai.

## Interview Tip

- **VARCHAR = Small/Medium Text**
- **TEXT = Large Text**


# 23. What are Constraints in SQL?

## Answer

Constraints SQL me rules hote hain jo table ke data ki accuracy aur integrity maintain karte hain.

Ye ensure karte hain ki table me sirf valid data hi store ho.

## Important Points

- Data validation ke liye use hote hain.
- Invalid data insert hone se rokte hain.
- Data integrity maintain karte hain.

---


# 24. What are the Different Types of Constraints?

## Answer

SQL me commonly use hone wale Constraints:

- **NOT NULL** → NULL values allow nahi karta.
- **UNIQUE** → Duplicate values allow nahi karta.
- **PRIMARY KEY** → Har record ko uniquely identify karta hai.
- **FOREIGN KEY** → Do tables ke beech relationship create karta hai.
- **CHECK** → Specific condition ko validate karta hai.
- **DEFAULT** → Default value set karta hai.

## Interview Tip

Most Important Constraints:

- NOT NULL
- UNIQUE
- PRIMARY KEY
- FOREIGN KEY
- CHECK
- DEFAULT


# 25. What is the DEFAULT Constraint?

## Answer

DEFAULT Constraint kisi column ke liye default value set karta hai.

Agar user value provide nahi karta, to default value automatically insert ho jati hai.

## Important Points

- Default value automatically assign hoti hai.
- NULL values se bachne me help karta hai.
- Data consistency maintain karta hai.

---


# 26. What is the CHECK Constraint?

## Answer

CHECK Constraint kisi column me insert hone wali value ko validate karta hai.

Ye ensure karta hai ki value specified condition ko follow kare.

## Important Points

- Data validation ke liye use hota hai.
- Invalid data insert hone se rokta hai.
- Custom conditions apply kar sakte hain.

---


# 27. What is the NOT NULL Constraint?

## Answer

NOT NULL Constraint ensure karta hai ki column me NULL value store na ho.

Har record ke liye value dena mandatory hota hai.

## Important Points

- NULL values allow nahi karta.
- Mandatory fields ke liye use hota hai.
- Data completeness ensure karta hai.

---


# 28. What is the UNIQUE Constraint?

## Answer

UNIQUE Constraint ensure karta hai ki column ki sabhi values unique hon.

Duplicate values allow nahi hoti.

## Important Points

- Duplicate values allow nahi karta.
- Data uniqueness maintain karta hai.
- Ek table me multiple UNIQUE Constraints ho sakte hain.


# 29. What is the Difference Between SQL and NoSQL?

| Feature | SQL | NoSQL |
|----------|----------|----------|
| Full Form | Structured Query Language | Not Only SQL |
| Database Type | Relational Database | Non-Relational Database |
| Data Format | Tables (Rows & Columns) | JSON, Documents, Key-Value, Graph |
| Schema | Fixed Schema | Flexible Schema |
| Scalability | Vertical Scaling | Horizontal Scaling |
| Relationships | Supports Relationships using Keys | Limited Relationship Support |
| Query Language | Uses SQL | Different Query Methods |
| ACID Properties | Fully Supported | Generally Limited Support |
| Best For | Structured Data | Unstructured / Semi-Structured Data |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Cassandra, Redis, CouchDB |


# Sample Table

## Employees

| Emp_ID | Name | Department | Salary |
|---------|---------|------------|---------|
| 1 | Rahul | IT | 50000 |
| 2 | Mohit | HR | 40000 |
| 3 | Amit | IT | 60000 |
| 4 | Neha | Sales | 45000 |
| 5 | Priya | HR | 55000 |

---

# 30. What is the SELECT Statement?

Used to retrieve data from a table.

```sql
SELECT * FROM Employees;
```

---

# 31. What is the WHERE Clause?

Used to filter records.

```sql
SELECT * FROM Employees
WHERE Department = 'IT';
```

---

# 32. What is the ORDER BY Clause?

Used to sort data.

```sql
SELECT * FROM Employees
ORDER BY Salary DESC;
```

---

# 33. What is the GROUP BY Clause?

Used to group rows with same values.

```sql
SELECT Department, COUNT(*)
FROM Employees
GROUP BY Department;
```

---

# 34. What is the HAVING Clause?

Used to filter grouped data.

```sql
SELECT Department, COUNT(*)
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 1;
```

---

# 35. What is the DISTINCT Keyword?

Used to return unique values.

```sql
SELECT DISTINCT Department
FROM Employees;
```

---

# 36. What is the LIMIT Clause?

Used to limit number of records returned.

```sql
SELECT * FROM Employees
LIMIT 3;
```

---

# 37. What is the BETWEEN Operator?

Used to select values within a range.

```sql
SELECT * FROM Employees
WHERE Salary BETWEEN 40000 AND 55000;
```

---

# 38. What is the IN Operator?

Used to match multiple values.

```sql
SELECT * FROM Employees
WHERE Department IN ('IT', 'HR');
```

---

# 39. What is the EXISTS Operator?

Checks whether a subquery returns any rows.

```sql
SELECT Name
FROM Employees e
WHERE EXISTS (
    SELECT 1
    FROM Employees
    WHERE Salary > 55000
);
```

---

# 40. What is the LIKE Operator?

Used for pattern matching.

```sql
SELECT * FROM Employees
WHERE Name LIKE 'R%';
```

## Interview Tip

- SELECT → Data Fetch
- WHERE → Filter Rows
- ORDER BY → Sort Data
- GROUP BY → Group Data
- HAVING → Filter Groups
- DISTINCT → Unique Values
- LIMIT → Restrict Rows
- BETWEEN → Range Check
- IN → Multiple Values Check
- EXISTS → Check Subquery Result
- LIKE → Pattern Matching


# 41. What are Wildcards in SQL?

## Answer

Wildcards special characters hote hain jo `LIKE` operator ke sath pattern matching ke liye use hote hain.

### Common Wildcards

- `%` → Any number of characters
- `_` → Single character

```sql
SELECT * FROM Employees
WHERE Name LIKE 'R%';
```

---

# 42. What is the Difference Between LIKE and IN?

| LIKE | IN |
|--------|--------|
| Pattern matching ke liye use hota hai | Multiple exact values match karne ke liye use hota hai |
| Wildcards support karta hai | Wildcards support nahi karta |
| Example: 'R%' | Example: ('IT', 'HR') |

---

# 43. What is the Difference Between WHERE and GROUP BY?

| WHERE | GROUP BY |
|---------|---------|
| Rows ko filter karta hai | Similar rows ko group karta hai |
| Grouping se pehle execute hota hai | Data ko group karta hai |
| Aggregate functions ke bina use hota hai | Aggregate functions ke sath use hota hai |

---

# 44. What is the CASE Statement?

## Answer

CASE Statement SQL me conditional logic apply karne ke liye use hota hai.

Ye IF-ELSE ki tarah kaam karta hai.

```sql
SELECT Name,
CASE
    WHEN Salary > 50000 THEN 'High'
    ELSE 'Low'
END AS Salary_Status
FROM Employees;
```

---

# 45. What is a Subquery?

## Answer

Subquery ek query ke andar likhi gayi dusri query hoti hai.

Iska result main query me use kiya jata hai.

```sql
SELECT *
FROM Employees
WHERE Salary >
(
    SELECT AVG(Salary)
    FROM Employees
);
```

## Interview Tip

- Wildcards → Pattern Matching
- LIKE → Pattern Search
- IN → Multiple Exact Values
- CASE → IF-ELSE in SQL
- Subquery → Query Inside Query


# 46. What is the Difference Between Subquery and Join?

| Subquery | Join |
|-----------|-----------|
| Query ke andar query hoti hai | Multiple tables ko combine karta hai |
| Pehle inner query execute hoti hai | Tables ek sath process hoti hain |
| Complex queries me useful hoti hai | Related data fetch karne ke liye useful hota hai |
| Large data par slow ho sakti hai | Generally faster hota hai |
| Readability kabhi-kabhi kam ho sakti hai | Readability better hoti hai |

## Interview Tip

- **Subquery = Query Inside Query**
- **Join = Combine Multiple Tables**


# 48. What is a Nested Query?

## Answer

Nested Query ek query hoti hai jo kisi dusri query ke andar likhi jati hai.

Isse Subquery bhi kaha jata hai.

```sql
SELECT *
FROM Employees
WHERE Salary >
(
    SELECT AVG(Salary)
    FROM Employees
);
```

## Interview Tip

**Nested Query = Query Inside Another Query**

---


# Normalization Questions

# 100. What is Normalization?

## Answer

Normalization database design technique hai jiska purpose **data redundancy (duplicate data)** ko reduce karna aur **data consistency** maintain karna hota hai.

Normalization me bade table ko chhote-chhote related tables me divide kiya jata hai.

### Benefits

- Duplicate data kam hota hai.
- Data consistency improve hoti hai.
- Data maintenance easy ho jati hai.

---

# 101. Why is Normalization Important?

## Answer

Normalization important hai kyunki ye database ko efficient aur organized banati hai.

### Advantages

- Data duplication reduce hoti hai.
- Data inconsistency avoid hoti hai.
- Storage space save hota hai.
- Insert, Update aur Delete anomalies reduce hoti hain.

### Example

Agar employee aur department data ek hi table me ho to department information baar-baar repeat hogi.

Normalization ke baad department ka alag table bana diya jata hai.

---

# 102. What is 1NF (First Normal Form)?

## Rule

- Har column me single value honi chahiye.
- Repeating groups nahi hone chahiye.

### Wrong Table

| Emp_ID | Name | Skills |
|---------|--------|----------|
| 1 | Rahul | SQL, Python |

Skills column me multiple values hain.

### Correct Table (1NF)

| Emp_ID | Name | Skill |
|---------|--------|---------|
| 1 | Rahul | SQL |
| 1 | Rahul | Python |

### Remember

**1NF = No Multiple Values in a Column**

---

# 103. What is 2NF (Second Normal Form)?

## Rule

- Table 1NF me honi chahiye.
- Partial Dependency remove honi chahiye.

### Example

| Student_ID | Course_ID | Student_Name |
|------------|------------|--------------|

Composite Key:

```
(Student_ID, Course_ID)
```

Problem:

`Student_Name` sirf `Student_ID` par depend karta hai.

Solution:

Student information ko alag table me move kar do.

### Remember

**2NF = Remove Partial Dependency**

---

# 104. What is 3NF (Third Normal Form)?

## Rule

- Table 2NF me honi chahiye.
- Transitive Dependency remove honi chahiye.

### Example

| Emp_ID | Emp_Name | Dept_ID | Dept_Name |
|---------|----------|---------|-----------|

Problem:

```
Emp_ID → Dept_ID
Dept_ID → Dept_Name
```

Dept_Name indirectly Emp_ID par depend kar raha hai.

Solution:

Department ko alag table me move karo.

### Remember

**3NF = Remove Transitive Dependency**

---

# 105. What is BCNF (Boyce-Codd Normal Form)?

## Answer

BCNF 3NF ka advanced version hai.

### Rule

Har determinant candidate key hona chahiye.

### Remember

**BCNF > 3NF**

BCNF data redundancy ko aur zyada reduce karti hai.

### Interview Tip

Aksar interview me itna answer kaafi hota hai:

> BCNF is an advanced version of 3NF where every determinant must be a candidate key.

---

# 106. What is Denormalization?

## Answer

Denormalization Normalization ka opposite process hai.

Isme performance improve karne ke liye multiple tables ko merge karke duplicate data intentionally store kiya jata hai.

### Why Use?

- Faster data retrieval
- Fewer joins required

### Drawback

- Data redundancy increase hoti hai.

### Remember

**Normalization = Reduce Duplication**

**Denormalization = Improve Performance**

---

# 107. What are the Advantages and Disadvantages of Normalization?

## Advantages

- Data redundancy reduce hoti hai.
- Data consistency improve hoti hai.
- Storage efficient hota hai.
- Data maintenance easy hoti hai.
- Insert, Update, Delete anomalies reduce hoti hain.

## Disadvantages

- More tables create hoti hain.
- Joins zyada lagte hain.
- Complex queries ho sakti hain.
- Read performance kabhi-kabhi slow ho sakti hai.

---

# Quick Revision

| Normal Form | Purpose |
|------------|----------|
| 1NF | Remove Multi-Valued Columns |
| 2NF | Remove Partial Dependency |
| 3NF | Remove Transitive Dependency |
| BCNF | Every Determinant Must Be Candidate Key |

---

# Easy Interview Trick

### 1NF

```
One Cell = One Value
```

### 2NF

```
Remove Partial Dependency
```

### 3NF

```
Remove Transitive Dependency
```

### BCNF

```
Every Determinant = Candidate Key
```

### Denormalization

```
More Performance, More Redundancy
```


# Sample Table

| Emp_ID | Name | Salary |
|---------|--------|---------|
| 1 | Rahul | 60000 |
| 2 | Mohit | 50000 |
| 3 | Amit | 50000 |
| 4 | Neha | 40000 |

---

# 111. What is ROW_NUMBER()?

## Answer

ROW_NUMBER() har row ko unique sequential number assign karta hai.

Agar values same bhi ho, tab bhi row number unique hota hai.

### Query

```sql
SELECT Name, Salary,
ROW_NUMBER() OVER(ORDER BY Salary DESC) AS Row_Num
FROM Employees;
```

### Output

| Name | Salary | Row_Num |
|--------|---------|---------|
| Rahul | 60000 | 1 |
| Mohit | 50000 | 2 |
| Amit | 50000 | 3 |
| Neha | 40000 | 4 |

### Remember

**ROW_NUMBER() = Unique Number for Every Row**

---

# 112. What is RANK()?

## Answer

RANK() ranking assign karta hai.

Same values ko same rank milta hai, lekin next rank skip ho jata hai.

### Query

```sql
SELECT Name, Salary,
RANK() OVER(ORDER BY Salary DESC) AS Rank_No
FROM Employees;
```

### Output

| Name | Salary | Rank_No |
|--------|---------|---------|
| Rahul | 60000 | 1 |
| Mohit | 50000 | 2 |
| Amit | 50000 | 2 |
| Neha | 40000 | 4 |

### Notice

Rank 3 skip ho gaya.

### Remember

**RANK() = Same Rank + Gap Allowed**

---

# 113. What is DENSE_RANK()?

## Answer

DENSE_RANK() bhi ranking assign karta hai.

Same values ko same rank milta hai, lekin next rank skip nahi hota.

### Query

```sql
SELECT Name, Salary,
DENSE_RANK() OVER(ORDER BY Salary DESC) AS Dense_Rank
FROM Employees;
```

### Output

| Name | Salary | Dense_Rank |
|--------|---------|------------|
| Rahul | 60000 | 1 |
| Mohit | 50000 | 2 |
| Amit | 50000 | 2 |
| Neha | 40000 | 3 |

### Remember

**DENSE_RANK() = Same Rank + No Gap**

---

# Difference Between ROW_NUMBER(), RANK() and DENSE_RANK()

| Name | Salary | ROW_NUMBER | RANK | DENSE_RANK |
|--------|---------|------------|------|------------|
| Rahul | 60000 | 1 | 1 | 1 |
| Mohit | 50000 | 2 | 2 | 2 |
| Amit | 50000 | 3 | 2 | 2 |
| Neha | 40000 | 4 | 4 | 3 |

---

# 115. What is LEAD() and LAG()?

## LEAD()

LEAD() next row ki value access karne ke liye use hota hai.

### Query

```sql
SELECT Name,
Salary,
LEAD(Salary) OVER(ORDER BY Salary) AS Next_Salary
FROM Employees;
```

### Output

| Name | Salary | Next_Salary |
|--------|---------|------------|
| Neha | 40000 | 50000 |
| Mohit | 50000 | 50000 |
| Amit | 50000 | 60000 |
| Rahul | 60000 | NULL |

---

## LAG()

LAG() previous row ki value access karne ke liye use hota hai.

### Query

```sql
SELECT Name,
Salary,
LAG(Salary) OVER(ORDER BY Salary) AS Previous_Salary
FROM Employees;
```

### Output

| Name | Salary | Previous_Salary |
|--------|---------|----------------|
| Neha | 40000 | NULL |
| Mohit | 50000 | 40000 |
| Amit | 50000 | 50000 |
| Rahul | 60000 | 50000 |

---

## Remember

- **ROW_NUMBER()** → Unique Number
- **RANK()** → Same Rank + Gap
- **DENSE_RANK()** → Same Rank + No Gap
- **LEAD()** → Next Row Value
- **LAG()** → Previous Row Value


# 108. What is a CTE (Common Table Expression)?

## Answer

CTE (Common Table Expression) ek temporary result set hota hai jo query ke andar define kiya jata hai aur usi query me use kiya jata hai.

Ye complex queries ko readable aur manageable banata hai.

### Syntax

```sql
WITH EmployeeCTE AS
(
    SELECT *
    FROM Employees
)
SELECT *
FROM EmployeeCTE;
```

### Benefits

- Query readable ho jati hai.
- Complex subqueries ko simplify karta hai.
- Recursive queries me use hota hai.

### Remember

**CTE = Temporary Named Result Set**

---

# 110. What are Window Functions?

## Answer

Window Functions rows par calculations perform karti hain bina rows ko group kiye.

Ye har row ke liye result return karti hain.

### Common Window Functions

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LEAD()
- LAG()

### Example

```sql
SELECT Name,
Salary,
ROW_NUMBER() OVER(ORDER BY Salary DESC)
FROM Employees;
```

### Benefits

- Ranking
- Running Totals
- Previous/Next Row Comparison

### Remember

**Window Functions = Calculation Without Grouping Rows**

---

# 116. What is a Temporary Table?

## Answer

Temporary Table ek temporary table hoti hai jo session ya connection ke duration tak exist karti hai.

Session end hote hi automatically delete ho jati hai.

### Example

```sql
CREATE TEMPORARY TABLE Temp_Employees
(
    ID INT,
    Name VARCHAR(50)
);
```

### Uses

- Temporary data store karna
- Complex calculations
- Reporting

### Remember

**Temporary Table = Temporary Storage**

---

# 117. What is a Trigger?

## Answer

Trigger ek special stored program hota hai jo automatically execute hota hai jab table par INSERT, UPDATE ya DELETE operation perform hota hai.

### Example

```sql
CREATE TRIGGER trg_insert
AFTER INSERT
ON Employees
FOR EACH ROW
...
```

### Uses

- Audit Logs
- Data Validation
- Automatic Updates

### Remember

**Trigger = Automatic Action on Database Event**

---

# 118. What is a Cursor?

## Answer

Cursor ek database object hai jo records ko row-by-row process karne ke liye use hota hai.

Normally SQL set-based hoti hai, lekin Cursor row-by-row processing allow karta hai.

### Uses

- Complex row processing
- Custom business logic

### Drawback

- Slow ho sakta hai large data par.

### Remember

**Cursor = Process Records One by One**

---

# 119. What is a Sequence?

## Answer

Sequence ek database object hai jo unique numeric values generate karta hai.

Ye mostly Primary Key generate karne ke liye use hota hai.

### Example

```sql
CREATE SEQUENCE emp_seq
START WITH 1
INCREMENT BY 1;
```

### Benefits

- Unique values generate karta hai.
- Auto numbering provide karta hai.

### Remember

**Sequence = Auto Number Generator**

---

# 120. What is Database Optimization?

## Answer

Database Optimization ka purpose database ki performance improve karna hota hai.

Isse queries faster execute hoti hain aur resources efficiently use hote hain.

### Techniques

- Indexing
- Query Optimization
- Proper Database Design
- Normalization

### Remember

**Database Optimization = Better Performance**

---

# 121. How do you Improve SQL Query Performance?

## Answer

SQL Query Performance improve karne ke common methods:

### 1. Use Indexes

Frequently searched columns par indexes lagao.

### 2. Avoid SELECT *

Sirf required columns fetch karo.

```sql
SELECT Name, Salary
FROM Employees;
```

### 3. Use WHERE Clause

Unnecessary records fetch mat karo.

```sql
SELECT *
FROM Employees
WHERE Department = 'IT';
```

### 4. Avoid Unnecessary Joins

Sirf required tables ko join karo.

### 5. Use Proper Data Types

Correct data types storage aur performance dono improve karte hain.

### 6. Analyze Execution Plan

Slow queries identify karne ke liye execution plan check karo.

### Interview Answer

**Indexes, proper filtering, avoiding SELECT *, query optimization aur good database design se SQL query performance improve ki ja sakti hai.**

---

# Quick Revision

| Term | Meaning |
|---------|---------|
| CTE | Temporary Named Result Set |
| Window Function | Row-wise Calculation |
| Temporary Table | Temporary Data Storage |
| Trigger | Automatic Database Action |
| Cursor | Row-by-Row Processing |
| Sequence | Auto Number Generator |
| Database Optimization | Performance Improvement |
| Query Optimization | Faster Query Execution |
