This project connects a Java program to a relational database (MySQL or PostgreSQL) using JDBC and allows performing CRUD operations (Create, Read, Update, Delete) on employee records.

Tools Used:

Java (JDK 8 or above)

MySQL or PostgreSQL

JDBC Driver (Connector/J for MySQL or PostgreSQL JDBC Driver)

VS Code or any Java IDE


Database Setup:

1. Install MySQL or PostgreSQL.


2. Create a database named employeedb.


3. Create an employees table:

For MySQL:

CREATE DATABASE employeedb;
USE employeedb;

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    position VARCHAR(100),
    salary DOUBLE
);

For PostgreSQL:

CREATE DATABASE employeedb;

CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    position VARCHAR(100),
    salary DOUBLE PRECISION
);



Features:

Add a new employee with name, position, and salary.

View all employees.

Update employee details using employee ID.

Delete employee using employee ID.


Java Classes:

1. DBConnection → Establishes database connection.


2. Employee → Model class with fields (id, name, position, salary).


3. EmployeeDAO → Contains methods for CRUD operations.


4. EmployeeDatabaseApp → Main class with a menu-driven console interface.



Steps to Run:

1. Add JDBC driver jar file to classpath.


2. Update database username and password in DBConnection class.


3. Compile and run the project:

javac EmployeeDatabaseApp.java
java EmployeeDatabaseApp


4. Use the menu to perform Add, View, Update, and Delete operations.



Expected Output:

Program starts with a menu.

User can enter choices to manage employee records.

Results are displayed in the console
