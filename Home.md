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

### Q12. Write a query to fetch all the records from the EmployeeInfo table ordered by EmpLname in descending order and Department in the ascending order.
`SELECT * FROM EmployeeInfo ORDER BY EmpFname desc, Department asc;`

### Q13. Write a query to fetch details of employees whose EmpLname ends with an alphabet ‘A’ and contains five alphabets.
`SELECT * FROM EmployeeInfo WHERE EmpLname LIKE '____a';`

### Q14. Write a query to fetch details of all employees excluding the employees with first names, “Sanjay” and “Sonia” from the EmployeeInfo table.
`SELECT * FROM EmployeeInfo WHERE EmpFname NOT IN ('Sanjay','Sonia');`

### Q15. Write a query to fetch details of employees with the address as “DELHI(DEL)”.
`SELECT * FROM EmployeeInfo WHERE Address LIKE 'DELHI(DEL)%';`

### Q16. Write a query to fetch all employees who also hold the managerial position.
`SELECT E.EmpFname, E.EmpLname, P.EmpPosition 
FROM EmployeeInfo E INNER JOIN EmployeePosition P ON
E.EmpID = P.EmpID AND P.EmpPosition IN ('Manager');`

### Q17. Write a query to fetch the department-wise count of employees sorted by department’s count in ascending order.
`SELECT Department, count(EmpID) AS EmpDeptCount 
FROM EmployeeInfo GROUP BY Department 
ORDER BY EmpDeptCount ASC;`

### Q18. Write a query to calculate the even and odd records from a table.
`SELECT EmpID FROM (SELECT rowno, EmpID from EmployeeInfo) WHERE MOD(rowno,2)=0;`
`SELECT EmpID FROM (SELECT rowno, EmpID from EmployeeInfo) WHERE MOD(rowno,2)=1;`

### Q19. Write a SQL query to retrieve employee details from EmployeeInfo table who have a date of joining in the EmployeePosition table.
`SELECT * FROM EmployeeInfo E 
WHERE EXISTS 
(SELECT * FROM EmployeePosition P WHERE E.EmpId = P.EmpId);`

### Q20. Write a query to fetch 50% records from the EmployeeInfo table.
`SELECT  * from EmployeeInfo LIMIT (SELECT COUNT(*) from EmployeeInfo)/2`

