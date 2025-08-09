# Assignemnt Number 1 [ 05-Aug-2025 ] 

Question 1: Select all columns from the EMPLOYEES table. 

Answer: COMMAND - `select * from employees;`

<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/d8edc034-064c-4d28-ba05-246e1aa2393b" />

Question 2: Retrieve the first and last names of all employees.

Answer: COMMAND - `select first_name,last_name from employees;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/eea5cc19-9d33-486d-a916-dd363d2b6c8f" />

Question 3: Show all employees whose salary greater then 4000 or less then 14000.

Answer: COMMAND - `select * from employees where salary >4000 or salary <14000;`

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/b53cfc63-215c-4759-b5a0-94a2bb1300c6" />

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