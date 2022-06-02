# SQL Query

![](https://www.linkpicture.com/q/Screenshot-from-2022-06-02-21-37-35.png)

### Q1. Write a query to fetch the EmpFname from the EmployeeInfo table in upper case and use the ALIAS name as EmpName.
`SELECT UPPER(EmpFname AS EmpName FROM EmployeeInfo;`

### Q2. Write a query to fetch the number of employees working in the department ‘HR’.
`Select * from employees where department = "HR"`

### Q3. Write a query to get the current date.
``

### Q4. Write a query to retrieve the first four characters of  EmpLname from the EmployeeInfo table.
`SELECT SUBSTRING(EmpLname, 1, 4) FROM EmployeeInfo;`

### Q5. Write a query to fetch only the place name(string before brackets) from the Address column of EmployeeInfo table.
`SELECT SUBSTRING(Address, 1, CHARINDEX('(',Address)) FROM EmployeeInfo;`

### Q6. Write a query to create a new table which consists of data and structure copied from the other table.
`CREATE TABLE NewTable AS SELECT * FROM EmployeeInfo;`

### Q7. Write q query to find all the employees whose salary is between 50000 to 100000.
`SELECT * FROM EmployeePosition WHERE Salary BETWEEN '50000' AND '100000';`

