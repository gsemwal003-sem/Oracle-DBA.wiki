1. Display the first name in uppercase for all employees -select upper(first_name)from employees;
2. Show the last name in lowercase for all employees whose salary is greater than
10000====>  select last_name,lower(last_name)from employees where salary >10000;.
3. Display employee full names in the format LAST_NAME, First_Name.
4. Extract the first 4 characters of each employee's first name-->>select first_name,substr(first_name,1,4)from employees;
5. Show the length of each employee's email address-->>select email, length(email) from employees;
6. Find employees whose first name ends with ‘n’-->>select first_name from employees where first_name like '%n';
7. Find the total number of employees in the Employee Table-->>select count(first_name) from employees;
8. Find the highest salary in the Employee Table-->>select max(salary) from employees;
9. Find the lowest salary in the Employee Table--=select lowest(salary) from employees;
10. Display the total salary paid to all employees.select sum(salary) from employees;
11. Find the average salary in theEmployees table -->>select avg(salary) from employees; select round(avg(salary),2)from employees;
12. Count how many employees have commission percentages recorded--->>SELECT count(commission_pct)from employees;.
13. Find the number of distinct job IDs in the Employees table--=-=select distinct(job_id)from employees;
14. Display the total number of departments in the Departments table--select count(department_id) from employees;
15. Find the sum of all salaries for department 50-select sum(salary)from employees where department_id = 50;