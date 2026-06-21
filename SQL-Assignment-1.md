<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Linux SQL DBA Assignment - SQL Queries (EMPLOYEES Table)</h1><h2>Objective</h2><p>Practice basic SQL operations using the <code inline="">EMPLOYEES</code> table:</p><ul><li><p>Data retrieval using <code inline="">SELECT</code></p></li><li><p>Filtering records using <code inline="">WHERE</code></p></li><li><p>Pattern matching using <code inline="">LIKE</code></p></li><li><p>Working with <code inline="">NULL</code></p></li><li><p>Using arithmetic expressions</p></li><li><p>Using aliases</p></li></ul><hr><h1>Question 1: Select all columns from the EMPLOYEES table</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">*</code> selects all columns from the table.</p></li></ul><hr><h1>Question 2: Retrieve the first and last names of all employees</h1><h3>Query</h3><pre><code class="language-sql">SELECT first_name, last_name
FROM employees;
</code></pre><h3>Explanation</h3><ul><li><p>Retrieves only <code inline="">first_name</code> and <code inline="">last_name</code>.</p></li></ul><hr><h1>Question 3: Show all employees whose salary is greater than 4000 OR less than 14000</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE salary &gt; 4000
OR salary &lt; 14000;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">OR</code> returns rows satisfying either condition.</p></li></ul><blockquote><p>Note: This condition will return almost all employees because most values satisfy one of these conditions.</p></blockquote><hr><h1>Question 4: List employees whose salary is greater than 5000</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE salary &gt; 5000;
</code></pre><h3>Explanation</h3><ul><li><p>Filters employees earning above 5000.</p></li></ul><hr><h1>Question 5: Find employees who work in department 90</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE department_id = 90;
</code></pre><h3>Explanation</h3><ul><li><p>Displays employees belonging to department 90.</p></li></ul><hr><h1>Question 6: Display employees whose job_id is 'MAN'</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE job_id='MAN';
</code></pre><h3>Explanation</h3><ul><li><p>Filters employees having job ID <code inline="">MAN</code>.</p></li></ul><blockquote><p>Note: In Oracle HR schema, manager roles are usually like <code inline="">FI_MAN</code>, <code inline="">SA_MAN</code>, etc.</p></blockquote><p>Alternative:</p><pre><code class="language-sql">SELECT *
FROM employees
WHERE job_id LIKE '%MAN';
</code></pre><hr><h1>Question 7: List employees without department</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE department_id IS NULL;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">IS NULL</code> checks for empty values.</p></li></ul><hr><h1>Question 8: Show employees with a commission percentage</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE commission_pct IS NOT NULL;
</code></pre><h3>Explanation</h3><ul><li><p>Finds employees receiving commission.</p></li></ul><hr><h1>Question 9: Get employees without a manager</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE manager_id IS NULL;
</code></pre><h3>Explanation</h3><ul><li><p>Displays employees not assigned a manager.</p></li></ul><hr><h1>Question 10: Retrieve employee names and salaries, PF = 10% of salary, HRA = 12% of salary and Total Salary</h1><p>Formula:</p><pre><code class="language-text">PF = Salary × 10%
HRA = Salary × 12%
Total Salary = Salary + HRA − PF
</code></pre><h3>Query</h3><pre><code class="language-sql">SELECT first_name,
       salary,
       salary*0.10 AS PF,
       salary*0.12 AS HRA,
       salary + (salary*0.12) - (salary*0.10) AS Total_Salary
FROM employees;
</code></pre><h3>Explanation</h3><ul><li><p>Calculates PF</p></li><li><p>Calculates HRA</p></li><li><p>Calculates total salary</p></li></ul><hr><h1>Question 11: Select employees whose last name starts with 'L'</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE last_name LIKE 'L%';
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">%</code> represents any number of characters.</p></li></ul><hr><h1>Question 12: Select job IDs from employees table</h1><h3>Query</h3><pre><code class="language-sql">SELECT job_id
FROM employees;
</code></pre><h3>Explanation</h3><ul><li><p>Retrieves only job IDs.</p></li></ul><hr><h1>Question 13: Find employees in department 50</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE department_id=50;
</code></pre><h3>Explanation</h3><ul><li><p>Filters records for department 50.</p></li></ul><hr><h1>Question 14: List employees with first names starting with 'A'</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE first_name LIKE 'A%';
</code></pre><h3>Explanation</h3><ul><li><p>Displays names beginning with A.</p></li></ul><hr><h1>Question 15: Find employees whose names contain letter 'e'</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE first_name LIKE '%e%';
</code></pre><h3>Explanation</h3><ul><li><p>Searches names containing <code inline="">e</code>.</p></li></ul><hr><h1>Question 16: Display employees whose first name starts with 'P' and working in department 80</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE first_name LIKE 'P%'
AND department_id=80;
</code></pre><h3>Explanation</h3><ul><li><p>Combines multiple conditions using <code inline="">AND</code>.</p></li></ul><hr><h1>Question 17: Show full name (first + last name) of each employee</h1><h3>Query</h3><pre><code class="language-sql">SELECT first_name || ' ' || last_name AS Full_Name
FROM employees;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">||</code> concatenates strings in Oracle SQL.</p></li></ul><hr><h1>Question 18: List employees where salary is between 3000 and 6000</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE salary BETWEEN 3000 AND 6000;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">BETWEEN</code> includes both values.</p></li></ul><p>Equivalent:</p><pre><code class="language-sql">SELECT *
FROM employees
WHERE salary &gt;=3000
AND salary &lt;=6000;
</code></pre><hr><h1>Question 19: Show employee first names who receive a commission</h1><h3>Query</h3><pre><code class="language-sql">SELECT first_name
FROM employees
WHERE commission_pct IS NOT NULL;
</code></pre><h3>Explanation</h3><ul><li><p>Displays first names of employees receiving commission.</p></li></ul><hr><h1>Question 20: List employees who don't receive a commission</h1><h3>Query</h3><pre><code class="language-sql">SELECT *
FROM employees
WHERE commission_pct IS NULL;
</code></pre><h3>Explanation</h3><ul><li><p>Displays employees without commission.</p></li></ul><hr><h1>Important Notes</h1>
Operator | Purpose
-- | --
= | Equal
> | Greater than
< | Less than
LIKE | Pattern matching
% | Multiple characters
IS NULL | Checks empty values
IS NOT NULL | Checks non-empty values
BETWEEN | Range search
AND | Both conditions true
OR | Any condition true

<hr><h1>Summary</h1><p>This assignment covers:</p><ul><li><p>Basic SELECT statements</p></li><li><p>Filtering data</p></li><li><p>NULL handling</p></li><li><p>Pattern matching</p></li><li><p>Arithmetic calculations</p></li><li><p>Alias usage</p></li><li><p>Logical operators</p></li></ul><p>These commands are commonly used in SQL DBA daily tasks and interviews.</p></body></html><!--EndFragment-->
</body>
</html>