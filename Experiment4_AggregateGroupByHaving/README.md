# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- Paste Question 1 here

```sql
-- Paste your SQL code below for Question 1
```

**Output:**

How many prescriptions were written in each frequency category (e.g., once daily, twice daily)?
```
SELECT 
Frequency,
COUNT(*) AS TotalPrescriptions
FROM 
Prescriptions
GROUP BY
Frequency
ORDER BY
Frequency ASC;
```
**output**

<img width="1216" height="595" alt="image" src="https://github.com/user-attachments/assets/2f4b48e2-f586-48cc-8a2d-ca9e95a42b8e" />



**Question 2**
How many medical records were created in each month?

```
SELECT 
strftime('%Y-%m',Date) AS Month,
COUNT(*) AS TotalRecords
FROM
MedicalRecords
GROUP BY
Month
ORDER BY
Month;
```

**Output:**

<img width="625" height="501" alt="image" src="https://github.com/user-attachments/assets/91258e4b-9851-4e84-902c-253d15249814" />



**Question 3**
What is the average dosage prescribed for each medication?
```
SELECT
Medication,
AVG(Dosage) AS AvgDosage
FROM
Prescriptions
GROUP BY
Medication
ORDER BY
Medication;
```

**Output:**

<img width="623" height="817" alt="image" src="https://github.com/user-attachments/assets/4f618b3c-a686-485d-9f7a-8b63c51f5cf1" />


**Question 4**
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee

id name age address salary Paul 32 California 20000 4 Mark 25 Richtown 65000 5 David 27 Texas 85000

```
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age>32;
```

**Output:**

<img width="397" height="372" alt="image" src="https://github.com/user-attachments/assets/9d56d163-d37f-41e4-a26c-355487e4e062" />



**Question 5**
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name type

```
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;
```

**Output:**

<img width="457" height="367" alt="image" src="https://github.com/user-attachments/assets/c975a7d1-9eb5-4051-93fa-0094a3e70ec5" />




**Question 6**

Write a SQL query to find the shortest email address in the customer table?

Table: customer

name type

id INTEGER name TEXT
city TEXT email TEXT phone INTEGER

```
SELECT name, email, LENGTH(email) AS min_email_length
FROM customer
ORDER BY min_email_length ASC
LIMIT 1;
```

**Output:**

<img width="1015" height="370" alt="image" src="https://github.com/user-attachments/assets/b320891e-dbcd-4215-a44a-ec3814f5fba2" />


**Question 7**

Write a SQL query to find the minimum purchase amount.

Sample table: orders ord_no purch_amt ord_date customer_id salesman_id

70001 150.5 2012-10-05 3005 5002 70009 270.65 2012-09-10 3001 5005 70002 65.26 2012-10-05 3002 5001

```
SELECT MIN(purch_amt) AS MINIMUM
FROM orders;
```

**Output:**

<img width="360" height="380" alt="image" src="https://github.com/user-attachments/assets/2c4dc1a0-6718-40f4-96c6-1ed3f03d5496" />



**Question 8**
Write the SQL query that achieves the grouping of data by city, calculates the total income for each city, and includes only those cities where the total income sum is greater than 200,000.

```
SELECT city, SUM(Income) AS Income
FROM employee
GROUP BY city
HAVING SUM(Income)>200000;
```

**Output:**

<img width="580" height="597" alt="image" src="https://github.com/user-attachments/assets/894e67f1-97ce-4f9f-98ac-9483f89139ad" />



**Question 9**
Write the SQL query that accomplishes the grouping of data by age intervals using the expression (age/5)5, calculates the minimum age for each group, and excludes groups where the minimum age is not less than 25.

```
SELECT (age/5)*5 AS age_group, MIN(age)
FROM customer1
GROUP BY (age/5)*5 
HAVING MIN(age)<25;
```

**Output:**

<img width="561" height="367" alt="image" src="https://github.com/user-attachments/assets/18f359cb-58da-4613-8d0b-bd70e92a451b" />



**Question 10**
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.

```
SELECT city, AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income)>500000;
```

**Output:**

<img width="582" height="495" alt="image" src="https://github.com/user-attachments/assets/67fa52c1-e8ee-4a38-8105-c86713b57507" />

## Screenshot of Module 4 SEB Completion Grades 

<img width="1063" height="96" alt="image" src="https://github.com/user-attachments/assets/dd326d99-589f-4c93-8885-0f8168d61784" />






## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
