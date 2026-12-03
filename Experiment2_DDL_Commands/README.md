# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**

Write a SQL Query to change the name of attribute "name" to "first_name" and add mobilenumber as number ,DOB as Date in the table Companies.

```
ALTER TABLE Companies RENAME COLUMN name TO first_name;
ALTER TABLE Companies ADD COLUMN mobilenumber number;
ALTER TABLE Companies ADD COLUMN DOB Date;
```

**Output:**

<img width="1228" height="453" alt="image" src="https://github.com/user-attachments/assets/41ec4e1a-855f-49f9-9b7e-9c523258d9c9" />


**Question 2**
Create a table named Orders with the following constraints: OrderID as INTEGER should be the primary key. OrderDate as DATE should be not NULL. CustomerID as INTEGER should be a foreign key referencing Customers(CustomerID).

```
 CREATE TABLE Orders(
OrderID INTEGER PRIMARY KEY,
OrderDate DATE NOT NULL,
CustomerID INTEGER,
FOREIGN KEY(CustomerID) REFERENCES Customers(CustomerID)
);
```

**Output:**

<img width="1222" height="363" alt="image" src="https://github.com/user-attachments/assets/7d1bba02-444a-47ef-95b0-6c18908876a3" />



**Question 3**

Create a table named Customers with the following columns:

CustomerID as INTEGER Name as TEXT Email as TEXT JoinDate as DATETIME

```
CREATE TABLE Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME );
```

**Output:**

<img width="1232" height="471" alt="image" src="https://github.com/user-attachments/assets/c2298a42-ac1d-4a24-b2df-97a4f8daeb37" />


**Question 4**

Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```
INSERT INTO Books SELECT* FROM Out_of_print_books;
```

**Output:**

<img width="1220" height="357" alt="image" src="https://github.com/user-attachments/assets/e91f2630-a8bd-44a1-aa28-fa1f8da48e4d" />



**Question 5**

Create a table named Department with the following constraints: DepartmentID as INTEGER should be the primary key. DepartmentName as TEXT should be unique and not NULL. Location as TEXT.

```
CREATE TABLE Department(
DepartmentID INT PRIMARY KEY,
DepartmentName TEXT UNIQUE NOT NULL,
Location TEXT);
```

**Output:**

<img width="1206" height="352" alt="image" src="https://github.com/user-attachments/assets/c0176e0b-3811-49ef-a568-32980c4c9521" />


**Question 6**

Write a SQL Query to add attribute Date_of_joining as Date and rename the attribute job_title as Designation in the table 'Employees'

```
ALTER TABLE Employees ADD Date_of_joining Date;
ALTER TABLE Employees RENAME COLUMN job_title TO Designation;
```

**Output:**

<img width="1222" height="396" alt="image" src="https://github.com/user-attachments/assets/bb4fa0a3-77b3-4e5c-b526-925b8e4987d8" />


**Question 7**

In the Products table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

ProductID Name Category Price Stock

106 Fitness Tracker Wearables 107 Laptop Electronics 999.99 50 108 Wireless Earbuds Accessories 100

```
INSERT INTO Products (ProductID, Name, Category, Price, Stock)
VALUES(106,'Fitness Tracker','Wearables',NULL,NULL);

INSERT INTO Products (ProductID, Name, Category, Price, Stock)
VALUES(107,'Laptop','Electronic','999.99','50');

INSERT INTO Products (ProductID, Name, Category, Price, Stock)
VALUES(108, 'Wireless Earbud', 'Accessorie', NULL, '100');
```

**Output:**

<img width="1217" height="360" alt="image" src="https://github.com/user-attachments/assets/18cfef0e-e383-49c7-8f33-4ed4675fec10" />


**Question 8**

Create a table named Shipments with the following constraints: ShipmentID as INTEGER should be the primary key. ShipmentDate as DATE. SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID). OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```
CREATE TABLE Shipments(
ShipmentID INT PRIMARY KEY,
ShipmentDate DATE,
SupplierID INT,
OrderID INT,
FOREIGN KEY(SupplierID) REFERENCES Suppliers(SupplierID),
FOREIGN KEY(OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1221" height="301" alt="image" src="https://github.com/user-attachments/assets/d772d0a2-f9a9-414e-bc30-c018b06bbbba" />


**Question 9**

Insert the below data into the Employee table, allowing the Department and Salary columns to take their default values.

EmployeeID Name Position

4 Emily White Analyst

Note: The Department and Salary columns will use their default values.

```
INSERT INTO Employee(EmployeeID,Name,Position)
VALUES(4,'Emily White','Analyst');
```

**Output:**

<img width="1222" height="387" alt="image" src="https://github.com/user-attachments/assets/e854d5a7-1536-4be9-951d-8375bcd88d99" />


**Question 10**

Create a new table named products with the following specifications: product_id as INTEGER and primary key. product_name as TEXT and not NULL. list_price as DECIMAL (10, 2) and not NULL. discount as DECIMAL (10, 2) with a default value of 0 and not NULL. A CHECK constraint at the table level to ensure: list_price is greater than or equal to discount discount is greater than or equal to 0 list_price is greater than or equal to 0

```
CREATE TABLE products(
product_id INT PRIMARY KEY,
product_name TEXT NOT NULL,
list_price DECIMAL(10,2) NOT NULL,
discount DECIMAL(10,2) NOT NULL DEFAULT 0,
CONSTRAINT products CHECK (
list_price >=discount
AND discount >=0
AND list_price >=0)
);
```

**Output:**

<img width="1222" height="347" alt="image" src="https://github.com/user-attachments/assets/8c09c151-57bf-419c-b715-fa278ea17db2" />
**Screenshot of Module 1 SEB Completion Grades**
<img width="690" height="97" alt="image" src="https://github.com/user-attachments/assets/bcdfca1f-90a9-436e-b990-451a10b19ecd" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
