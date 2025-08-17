# Assignemnt Number 1 [ 05-Aug-2025 ] 

Question 1: Select all columns from the EMPLOYEES table. 

Answer: COMMAND - `select * from employees;`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/d8edc034-064c-4d28-ba05-246e1aa2393b" />

Question 2: Retrieve the first and last names of all employees.

Answer: COMMAND - `select first_name,last_name from employees;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/eea5cc19-9d33-486d-a916-dd363d2b6c8f" />

Question 3: Show all employees whose salary greater then 4000 or less then 14000.

Answer: COMMAND - `select * from employees where salary >4000 and salary <14000;`

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/ed262765-7200-4011-b7be-de4ab7efe653" />

Question 4: List employees whose salary is greater than 5000.

Answer: COMMAND - `select * from employees where salary >5000;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/ca0097d5-93b8-41b1-b039-878a343277f6" />

Question 5: Find employees who work in department 90.

Answer: COMMAND - `select * from employees where department_id =90;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/ef7f2f28-7c4d-4ebc-959e-de577650a4e1" />

Question 6: Display employees whose job_id is 'SA_MAN'

Answer: COMMAND - `Select * from employees where job_id ='SA_MAN';`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/e1dde129-8c14-4c6c-94a1-5e9519ee92d2" />

Question 7: List employees without department_id.

Answer: COMMAND - `select * from employees where department_id is null;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/56ea7bc6-4764-4852-af53-e55c9ca38ea1" />

Question 8: Show employees with a commission percentage.

Answer: COMMAND - `select * from employees where commission_pct is not null;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/01e0b925-e483-457d-ac6c-330979fc2777" />

Question 9: Get employees without a manager.

Answer: COMMAND - `select * from employees where manager_id is null;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/7f573ef9-a1d5-432e-8c99-8d8fec433e22" />

Question 10: Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.

Answer: COMMAND - `SELECT first_name || ' ' || last_name "Employee Name", salary, salary * 0.10 "PF", salary * 0.12 "HRA", (salary + (salary * 0.12) - (salary * 0.10)) "Total Salary" from employees;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/836fa50c-b164-4336-b4aa-cca107da7750" />

Question 11: Select the employees whose last name start with ‘L’.

Answer: COMMAND - `select * from employees where last_name like 'L%';` 

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/3fa6a7c6-7e81-4f0c-90ba-2fc4790100cd" />

Question 12: Select only job IDs from employees table.

Answer: COMMAND - `select job_id from employees;`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/ce31395c-1bed-4152-b68a-035718e2ddd1" />

Question 13: Find the employees in department 50.

Answer: COMMAND - `select * from employees where department_id =50;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/90c19225-fe7a-425a-a020-16c9a280d45b" />

Question 14: List employees with first names starting with 'A'.

Answer: COMMAND - `select * from employees where first_name like 'A%';`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/56d4bb36-6e7e-40d3-9d79-fb98aa722960" />

Question 15: Find employees whose names contain the letter 'e'.

Answer: COMMAND - `select * from employees where first_name like '%e%' or last_name like '%e%'`

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/b24f2b88-a2c6-4d6a-bf80-735a2a80e068" />

Question 16: Display employees having First Name start with ‘P’ and working in department 80.

Answer: COMMAND - `select * from employees where first_name like 'P%' and department_id =80;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/c8815462-acec-40e1-b5e3-e732f0aa85ff" />

Question 17: Show the full name (first + last name) of each employee.

Answer: COMMAND - `select first_name || last_name "full_name" from employees;`

<img width="1135" height="718" alt="image" src="https://github.com/user-attachments/assets/5ac76444-f124-4f7d-9000-ac45cb2e510c" />

Question 18: List of employees whos getting the salary in between 3000 and 6000.

Answer: COMMAND - `Select * from employees where salary between 3000 and 6000;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/b2e0a739-e91a-4e0e-a17e-8ea9304f8dd4" />

Question 19: Show the employee’s first name who receive commission.

Answer: COMMAND - `select first_name from employees where commission_pct is not null;`

<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/07c152b8-d21f-4ffc-800d-09c8a4702aac" />

Question 20: List of employees who don’t receive commission.

Answer: COMMAND - `select first_name from employees where commission_pct is null;`

<img width="1918" height="1013" alt="image" src="https://github.com/user-attachments/assets/7d60fd39-26e0-4eef-8145-ce1356311a9f" />

## Assignemnt Number 2 [ 09-Aug-2025 ]

Question 1: Display the first name in uppercase for all employees.

Answer: COMMAND - `select first_name,upper (first_name) from employees;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/f70fbefb-1366-42bd-b32f-81ccef48f21a" />

Question 2: Show the last name in lowercase for all employees whose salary is greater than 10000.

Answer: COMMAND - `select last_name,lower (last_name),salary from employees where salary>10000;`

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/9e2f24a6-7503-471e-884a-0c99d9e4ae96" />

Question 3: Display employee full names in the format LAST_NAME, First_Name.

Answer: COMMAND - `select last_name|| ' ' ||first_name "full_name" from employees;`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/031e8556-94cc-4fc8-96c4-fc3e2f2fb861" />

Question 4: Extract the first 4 characters of each employee's first name.

Answer: COMMAND - `select first_name, substr(first_name,1,4) from employees;`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/078cd763-220f-48f4-8f2f-4a0fa337a839" />
 
Question 5: Show the length of each employee's email address.

Answer: COMMAND - `select first_name,email,length(email) from employees;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/5975119c-599e-486a-ac8d-50507c2af83f" />

Question 6: Find employees whose first name ends with ‘n’.

Answer: COMMAND - `select first_name from employees where first_name like '_%n';`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/75c13fe4-bf3c-44de-88ac-d111645b50e9" />

Question 7: Find the total number of employees in the Employee Table.

Answer: COMMAND - `select count(employee_id) from employees;`

<img width="821" height="513" alt="image" src="https://github.com/user-attachments/assets/4aec8f94-a7c8-412d-bc12-ccca4ac618e4" />

Question 8: Find the highest salary in the Employee Table.

Answer: COMMAND - `select max(salary) from employees;`

<img width="817" height="513" alt="image" src="https://github.com/user-attachments/assets/08bb4e20-2d00-4aec-b54d-7a45a523bff9" />

Question 9: Find the lowest salary in the Employee Table.

Answer: COMMAND - `select min(salary) from employees;`

<img width="818" height="515" alt="image" src="https://github.com/user-attachments/assets/d8aa5f21-167a-40f5-863c-0c258d901442" />

Question 10: Display the total salary paid to all employees.

Answer: COMMAND - `select sum(salary) from employees;`

<img width="817" height="516" alt="image" src="https://github.com/user-attachments/assets/2e34ab08-3a36-4103-bc54-7065cf941bc1" />

Question 11: Find the average salary in the Employees table. 

Answer: COMMAND - `select avg(salary) from employees;` AND only upto 2 decimal the COMMAND - `select round(avg(salary),2) from employees;`

<img width="877" height="550" alt="image" src="https://github.com/user-attachments/assets/514aecd3-02be-4bdb-870e-a60023c3ab98" />

Question 12: Count how many employees have commission percentages recorded.

Answer: COMMAND - `select count(commission_pct) from employees;`

<img width="816" height="515" alt="image" src="https://github.com/user-attachments/assets/8b72b41c-f640-49ff-bf4b-6517b8570a0b" />

Question 13: Find the number of distinct job IDs in the Employees table.

Answer: COMMAND - `select count(distinct(job_id)) from employees;`

<img width="817" height="512" alt="image" src="https://github.com/user-attachments/assets/e19ffa5e-3ccb-4152-936c-ff8dd0bcbd8e" />

Question 14: Display the total number of departments in the Departments table.

Answer: COMMAND - `select count(distinct(department_id)) from employees;` 

<img width="817" height="513" alt="image" src="https://github.com/user-attachments/assets/aba0cb0f-3be8-4192-8959-03706e0d1859" />

Question 15: Find the sum of all salaries for department 50.

Answer: COMMAND - `select sum(salary) from employees where department_id=50;`

<img width="817" height="513" alt="image" src="https://github.com/user-attachments/assets/d61b6201-5d42-454c-99c8-83cf58d828f2" />

### Assignemnt Number 3 [ 13-Aug-2025 ]

Question 1: Count the total number of employees.

Answer: COMMAND - `select count(employee_id) from employees;`

<img width="655" height="412" alt="image" src="https://github.com/user-attachments/assets/af4975ec-e04e-418e-bb9f-cb5224ab1349" />

Question 2: Get the average salary of all employees.

Answer: COMMAND - `select avg(salary) from employees;` 

<img width="637" height="402" alt="image" src="https://github.com/user-attachments/assets/4a346fd5-19ee-4bd9-88a2-409df7b59a68" />

Question 3: Find the maximum salary in the company.

Answer: COMMAND - `select max(salary) from employees;` 

<img width="656" height="413" alt="image" src="https://github.com/user-attachments/assets/e3b372de-a7c2-4dc5-ae59-dc159221ac33" />

Question 4: Get the minimum salary in department 80.

Answer: COMMAND - `select min(salary) from employees where department_id =80;`

<img width="654" height="413" alt="image" src="https://github.com/user-attachments/assets/f83fc017-9805-462a-a2b4-e3260c674394" />

Question 5: Get total salary paid by each departments.

Answer: COMMAND - `select department_id,sum(salary) from employees group by department_id;`

<img width="654" height="415" alt="image" src="https://github.com/user-attachments/assets/def03ff1-0382-40b6-a84c-d99d7495efd8" />

Question 6: Find number of employees per job title.

Answer: COMMAND - `select job_id,count(employee_id) from employees group by job_id;`

<img width="655" height="413" alt="image" src="https://github.com/user-attachments/assets/7c227bc5-b2a2-49f2-8ec0-4ae79cb33fad" />

Question 7: Get average salary per department.

Answer: COMMAND - `select department_id,avg(salary) from employees group by department_id;`

<img width="657" height="412" alt="image" src="https://github.com/user-attachments/assets/a2098ebb-70da-4a91-8b3b-c49cad7f7dbd" />

Question 8: Show departments with more than 5 employees.

Answer: COMMAND - `select department_id,count(employee_id) from employees group by department_id having count(employee_id)>5;`

<img width="657" height="413" alt="image" src="https://github.com/user-attachments/assets/e7e99b87-076e-4c35-be1b-ab8e040421b8" />

Question 9: Count how many managers exist.

Answer: COMMAND - `select count(distinct(manager_id)) from employees where manager_id is not null;`

<img width="711" height="429" alt="image" src="https://github.com/user-attachments/assets/b991717b-913d-4909-9264-b300252d4c8d" />

Question 10: Get average commission percentage (excluding NULLs).

Answer: COMMAND - `select avg(commission_pct) from employees where commission_pct is not null;`

<img width="712" height="428" alt="image" src="https://github.com/user-attachments/assets/f13ff0bc-31b7-496e-9122-76309216dc46" />

Question 11: Find job ID with highest average salary.

Answer: COMMAND - select job_id,avg(salary) from employees group by job_id order by avg(salary) desc;

<img width="654" height="413" alt="image" src="https://github.com/user-attachments/assets/99b9f01f-9f7e-4d42-a5e1-f1a5ba9a37f7" />

AND, If we want to see **_only job ID with the highest average salary_** then use `fetch first 1 row only` at the end.

COMMAND - `select job_id,avg(salary) from employees group by job_id order by avg(salary) desc fetch first 1 row only;` 

<img width="639" height="403" alt="image" src="https://github.com/user-attachments/assets/50769ee5-3ef6-4ea8-bdb1-d2a9914296ba" />

Question 12: Show job IDs with more than 3 employees.

Answer: COMMAND - `select count(employee_id), job_id from employees group by job_id having count(employee_id) >3;`

<img width="655" height="414" alt="image" src="https://github.com/user-attachments/assets/9a3fdd92-1fc9-468b-b8ef-d0c5b2c890f6" />

Question 13: Display department-wise minimum and maximum salaries.

Answer: COMMAND - `select department_id,min(salary),max(salary) from employees group by department_id;`

<img width="654" height="415" alt="image" src="https://github.com/user-attachments/assets/43d68326-02b0-4242-9191-6059f6412ea3" />

Question 14: List the total number of departments.

Answer: COMMAND - `select count(distinct(department_id)) from employees;`

<img width="656" height="413" alt="image" src="https://github.com/user-attachments/assets/b65976e3-749b-4b0e-a80e-e753ea7cefe7" />

Question 15: Find department with highest total salary paid.

Answer: COMMAND - `select department_id,sum(salary) from employees group by department_id order by sum(salary) desc;`

<img width="656" height="414" alt="image" src="https://github.com/user-attachments/assets/1d0fb2f8-ae15-4f66-ae6f-1d90ecef5c9f" />

AND, If we want to see **_only department with highest total salary paid_** then use `fetch first 1 row only` at the end.

COMMAND - `select department_id,sum(salary) from employees group by department_id order by sum(salary) desc fetch first 1 row only;`

<img width="656" height="412" alt="image" src="https://github.com/user-attachments/assets/b5789f6a-d4bc-482f-8a80-7a4b3ccb92c3" />

Question 16: Get number of employees hired each year.

Answer: COMMAND - 



Question 17: List departments where average salary > 5000.

Answer: COMMAND - `select department_id,avg(salary) from employees group by department_id having avg(salary)>5000;`

<img width="656" height="411" alt="image" src="https://github.com/user-attachments/assets/d57307d3-0d3c-4aa7-9b9c-bec74785ba68" />

Question 18: Count employees with and without managers.

Answer: COMMAND - 

#### Assignemnt Number 4 [ 16-Aug-2025 ]

Question 1: Join EMPLOYEES with DEPARTMENTS to show department names.

Answer: COMMAND - `select e.first_name, e.last_name, d.department_name from employees e inner join departments d ON e.department_id = d.department_id;`

<img width="655" height="414" alt="image" src="https://github.com/user-attachments/assets/a5799c1b-5dd6-4a0a-b014-6696a39616dd" />

Question 2: Display employees with their manager’s full name.

Answer: COMMAND - `select e.first_name || ' ' || e.last_name "employee_name", m.first_name || ' ' || m.last_name "manager_name" from employees e inner join employees m on e.manager_id = m.employee_id;`

<img width="656" height="414" alt="image" src="https://github.com/user-attachments/assets/0b7e5576-72a2-4c6a-b257-57bfd2009f98" />

Question 3: Show employee names along with job titles from jobs table.

Answer: COMMAND - `select e.first_name || ' ' || e.last_name "employee_name", j.job_title from employees e inner join jobs j on e.job_id = j.job_id;`

<img width="654" height="413" alt="image" src="https://github.com/user-attachments/assets/3b468f7e-57ff-42ae-9ef3-ff31b83d55d1" />

Question 4: List employees along with department name and location.

Answer: COMMAND - `select e.first_name || ' ' || e.last_name "employee_name", d.department_name, l.city from employees e inner join departments d on e.department_id = d.department_id inner join locations l on d.location_id = l.location_id;`

<img width="871" height="413" alt="image" src="https://github.com/user-attachments/assets/5503c9d6-e46d-42a8-844b-6b32708a6786" />

Question 5: Show employees and the names of their managers (self-join).

Answer: COMMAND - `select e.first_name || ' ' || e.last_name "employee_name", m.first_name || ' ' || m.last_name "manager_name" from employees e left join employees m on e.manager_id = m.employee_id;`

<img width="872" height="412" alt="image" src="https://github.com/user-attachments/assets/536c448c-4c1d-4e3c-907b-50dfb706a130" />

Question 6: Show employees in departments located in 'New York'.

Answer: COMMAND - 