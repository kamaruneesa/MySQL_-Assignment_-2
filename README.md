# MySQL_-Assignment_-2
## Querying Data



**Topic:** MySQL Data Retrieval, Filtering, Grouping & Joins  
**Format:** Structured Assignment Reference Guide

---

## 📑 Table of Contents
* [ 1: Foundations & Filtering]
* [ 2: Sorting, Limiting & Aggregations]
* [ 3: Grouping Data with `GROUP BY` & `HAVING`]
* [ 4: Relational Joins]

---

## Distinct Values:

- ⦿ a query to retrieve distinct salaries from the Employees table.

  **2. Alias (AS):**

- ⦿ Provide aliases for the "age" and "salary" columns as "Employee_Age" and
"Employee_Salary", respectively.

**3. Where Clause & Operators:**

- ⦿ Retrieve employees with a salary greater than ₹50000 and hired before
2016-01-01.
- ⦿ Find the employee whose designation is missing and fill it with "Data
Scientist".
## Sorting and Grouping Data:

**1. ORDER BY:**

- ⦿ Find employees sorted by department ID in ascending order and salary in
descending order.

**2. LIMIT:**

- ⦿ Display the first 5 employees hired in the year 2018.

**3. Aggregate Functions:**

- ⦿ Calculate the sum of all salaries in the Finance department.
- ⦿ Find the minimum age among all employees.

**4. GROUP BY:**

- ⦿ List the maximum salary for each location.
- ⦿ Calculate the average salary for each designation containing the word
'Analyst'.
**5. HAVING:**

- ⦿ Find departments with less than 3 employees.
- ⦿ Find locations with female employees whose average age is below 30.

## Joins:
**1. Inner Join:**

- ⦿ List employee names, their designations, and department names where
employees are assigned to a department.

**2. Left Join:**

- ⦿ List all departments along with the total number of employees in each
department, including departments with no employees.

**3. Right Join:**

- ⦿ Display all locations along with the names of employees assigned to each
location. If no employees are assigned to a location, display NULL for
employee name.
----
----
## =========================================================
   MySQL Assignment 2 - Querying Data

   ========================================================= 

## --- 1. Distinct Values:--- 
```select
distinct salary
from employees ;```

## -- 2. Alias (AS):  -- 
```select age as employee_age,
salary as employee_salary
from employees;```

## -- 3. Where Clause & Operators: --
``` select *
 from employees
 where salary>50000
 and hire_date< '2016-01-01';```
 
 ** update employees **
 set designetion ='Data scientist'
 where designetion is null
 or designetion=' ';
 
/* -- Sorting and Grouping Data: -- */
/* -- 1. ORDER BY:
select*
from employees
order by department_id asc,salary desc;
/* -- 2. LIMIT: -- */
 select*
 from employees 
 where year(hire_date)= 2018
 order by hire_date asc
 limit 5;
 
/* -- 3. Aggregate Functions: -- */
 select sum(e.salary)
 from employees e 
 join departments d on e. department_id=d.department_id
 where d.department_name= 'finance';
 
 select min(age) as min_age
 from employees;
 
 /* -- 4. GROUP BY: -- */
 
 select l.location,max(e.salary) as max_salary
 from employees e 
 
 join location l on e.location_id= l.location_id
 group by l.location_id,l.location;
 
 select designetion,
 avg(salary) as avg_salary
 from employees
 where designetion like '%Analyst%'
 group by designetion;
 
 /* -- 5. HAVING: -- */
 SELECT d.department_name,
       COUNT(e.employee_id) AS employee_count
FROM Departments d
LEFT JOIN Employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
HAVING COUNT(e.employee_id) < 3;

SELECT l.location,
       AVG(e.age) AS avg_female_age
FROM Employees e
JOIN Location l
  ON e.location_id = l.location_id
WHERE e.gender = 'F'
GROUP BY l.location_id, l.location
HAVING AVG(e.age) < 30;

/* -- Joins: -- */
/* -- 1. Inner Join: -- */
SELECT e.employee_name,
       e.designetion,
       d.department_name
FROM Employees e
INNER JOIN Departments d ON e.department_id = d.department_id;

/* -- 2. Left Join: -- */
SELECT d.department_name,
       COUNT(e.employee_id) AS total_employees
FROM Departments d
LEFT JOIN Employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;

/* -- 3. Right Join: -- */
SELECT l.location,
       e.employee_name
FROM Employees e
RIGHT JOIN Location l ON e.location_id = l.location_id;
 








 

