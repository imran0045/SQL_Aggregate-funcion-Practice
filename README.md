CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10, 2) CHECK (salary > 0),
    joining_date DATE NOT NULL,
    age INT CHECK (age >= 18)
);
Insert data into employees table
INSERT INTO employees (first_name, last_name, department, salary, joining_date, age) VALUES
('Amit', 'Sharma', 'IT', 60000.00, '2022-05-01', 29),
('Neha', 'Patel', 'HR', 55000.00, '2021-08-15', 32),
('Ravi', 'Kumar', 'Finance', 70000.00, '2020-03-10', 35),
('Anjali', 'Verma', 'IT', 65000.00, '2019-11-22', 28),
('Suresh', 'Reddy', 'Operations', 50000.00, '2023-01-10', 26);
select*from employees;
1--- find the total number of employee---
select count(*) AS total_employee
from employees;
2--find the average salary of all employee--
SELECT AVG(SALARY) AS AVERAGE_SALARY
FROM EMPLOYEES;
3--Find the Highest salary--
select Max(salary) as Highest_salary
from employees;
4--Find the lowest salary--
Select min(salary) As lowest_salary
From employees;
5--Find the total salary paid to all employees--
Select SUM(salary) as total_salary
from employees;
6--Find the number of employee in each department---
Select department,Count(*) As employee_count
from employees
Group By department;
7--Find the Average salary by department--
Select department, Avg (salary) As Average_salary
from employees
Group By Department;
8--Find the highest salary in each department--
Select department, Max(salary) AS Highest_salay
From employees
Group By Department;
9--Find department with more then 5 employees--
Select department,count(*) as employee_count
from employees
Group By department
Having count(*) >5;
10--Find the total salary fr each department--
Select department, sum (salary) As total_salary
from employees
Group by department;
11--find department where the average salary is greater than 50000--
Select department,Avg(salary) As Average_salary
from employees
group by department
Having avg(salary) >50000;
12--Findthe sceond highest salary--
Select Max(salary) As highest_salary
from employees
where salary< (
select max(salary)
from employees);
)

13--find department where total salary exceed 20000--
Select department ,sum(salary) as total_salary
from employees
group by department
having sum(salary)>20000;
14--Find the Average,Minimum,Maximum salary department wise--
Select Department,
	 Avg(salary) As average_salary,
	 Max(salary) As maximum_salary,
	 Min(salary) As Minimum_salary
From employees
Group By department;
