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

### Q8. Write a query to find the names of employees that begin with ‘S’.
`SELECT * FROM EmployeeInfo WHERE EmpFname LIKE 'S%';`

### Q9. Write a query to fetch top 3 records.
`SELECT * from EmployeePosition ORDER BY SALARY DESC LIMIT 3`

### Q10. Write a query to retrieve the EmpFname and EmpLname in a single column as “FullName”. The first name and the last name must be separated with space.
`SELECT CONCAT(EmpFname, ' ', EmpLname) AS 'FullName' FROM EmployeeInfo;`

### Q11. Write a query find number of employees whose DOB is between 02/05/1970 to 31/12/1975 and are grouped according to gender
`SELECT COUNT(*), Gender FROM EmployeeInfo WHERE DOB BETWEEN '02/05/1970 ' AND '31/12/1975' GROUP BY Gender;`