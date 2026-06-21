<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Linux SQL DBA Assignment – Aggregate Functions &amp; Grouping (EMPLOYEES Table)</h1><h2>Objective</h2><p>Practice SQL aggregate functions and grouping concepts using the <code inline="">EMPLOYEES</code> table:</p><ul><li><p>Aggregate Functions (<code inline="">COUNT</code>, <code inline="">AVG</code>, <code inline="">MAX</code>, <code inline="">MIN</code>, <code inline="">SUM</code>)</p></li><li><p>Grouping using <code inline="">GROUP BY</code></p></li><li><p>Filtering grouped data using <code inline="">HAVING</code></p></li><li><p>Date functions</p></li><li><p>Data analysis queries</p></li></ul><hr><h1>Question 1: Count the total number of employees</h1><h2>Objective</h2><p>Find the total employee records present in the table.</p><h2>Query</h2><pre><code class="language-sql">SELECT COUNT(*) AS Total_Employees
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">COUNT(*)</code> counts all rows in the table.</p></li><li><p><code inline="">AS</code> provides an alias name.</p></li></ul><h2>Notes</h2><ul><li><p><code inline="">COUNT(*)</code> includes all rows including NULL values.</p></li></ul><hr><h1>Question 2: Get the average salary of all employees</h1><h2>Objective</h2><p>Calculate average salary of employees.</p><h2>Query</h2><pre><code class="language-sql">SELECT AVG(salary) AS Average_Salary
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">AVG()</code> calculates mean value of salary.</p></li></ul><h2>Notes</h2><ul><li><p>NULL values are ignored automatically.</p></li></ul><hr><h1>Question 3: Find the maximum salary in the company</h1><h2>Objective</h2><p>Find the highest salary paid.</p><h2>Query</h2><pre><code class="language-sql">SELECT MAX(salary) AS Maximum_Salary
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">MAX()</code> returns the largest value.</p></li></ul><hr><h1>Question 4: Get the minimum salary in department 80</h1><h2>Objective</h2><p>Find the lowest salary in department 80.</p><h2>Query</h2><pre><code class="language-sql">SELECT MIN(salary) AS Minimum_Salary
FROM employees
WHERE department_id=80;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">MIN()</code> returns smallest salary.</p></li><li><p><code inline="">WHERE</code> filters department records.</p></li></ul><hr><h1>Question 5: Get total salary paid by each department</h1><h2>Objective</h2><p>Calculate department-wise total salary.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
SUM(salary) AS Total_Salary
FROM employees
GROUP BY department_id;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">SUM()</code> calculates total salary.</p></li><li><p><code inline="">GROUP BY</code> groups records by department.</p></li></ul><hr><h1>Question 6: Find number of employees per job title</h1><h2>Objective</h2><p>Count employees according to job role.</p><h2>Query</h2><pre><code class="language-sql">SELECT job_id,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY job_id;
</code></pre><h2>Explanation</h2><ul><li><p>Groups employees according to job ID.</p></li><li><p>Counts rows in each group.</p></li></ul><hr><h1>Question 7: Get average salary per department</h1><h2>Objective</h2><p>Calculate average salary department-wise.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
AVG(salary) AS Average_Salary
FROM employees
GROUP BY department_id;
</code></pre><h2>Explanation</h2><ul><li><p>Groups employees by department.</p></li><li><p>Calculates average salary.</p></li></ul><hr><h1>Question 8: Show departments with more than 5 employees</h1><h2>Objective</h2><p>Display departments having more than 5 employees.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY department_id
HAVING COUNT(*)&gt;5;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">HAVING</code> filters grouped data.</p></li><li><p><code inline="">COUNT(*)</code> checks employee count.</p></li></ul><h2>Notes</h2><ul><li><p><code inline="">WHERE</code> filters rows.</p></li><li><p><code inline="">HAVING</code> filters groups.</p></li></ul><hr><h1>Question 9: Count how many managers exist</h1><h2>Objective</h2><p>Find total managers in organization.</p><h2>Query</h2><pre><code class="language-sql">SELECT COUNT(DISTINCT manager_id) AS Total_Managers
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">DISTINCT</code> removes duplicate manager IDs.</p></li></ul><hr><h1>Question 10: Get average commission percentage excluding NULL values</h1><h2>Objective</h2><p>Calculate average commission.</p><h2>Query</h2><pre><code class="language-sql">SELECT AVG(commission_pct) AS Average_Commission
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">AVG()</code> automatically ignores NULL values.</p></li></ul><hr><h1>Question 11: Find job ID with highest average salary</h1><h2>Objective</h2><p>Identify highest paying job category.</p><h2>Query</h2><pre><code class="language-sql">SELECT job_id,
AVG(salary)
FROM employees
GROUP BY job_id
ORDER BY AVG(salary) DESC
FETCH FIRST 1 ROW ONLY;
</code></pre><h2>Explanation</h2><ul><li><p>Groups by job ID.</p></li><li><p>Sorts salary descending.</p></li><li><p>Fetches top record.</p></li></ul><hr><h1>Question 12: Show job IDs with more than 3 employees</h1><h2>Objective</h2><p>Find job categories with multiple employees.</p><h2>Query</h2><pre><code class="language-sql">SELECT job_id,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY job_id
HAVING COUNT(*)&gt;3;
</code></pre><h2>Explanation</h2><ul><li><p>Counts employees by job ID.</p></li><li><p>Displays jobs having more than 3 employees.</p></li></ul><hr><h1>Question 13: Display department-wise minimum and maximum salaries</h1><h2>Objective</h2><p>Find salary range in departments.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
MIN(salary) AS Minimum_Salary,
MAX(salary) AS Maximum_Salary
FROM employees
GROUP BY department_id;
</code></pre><h2>Explanation</h2><ul><li><p>Finds minimum and maximum salary for each department.</p></li></ul><hr><h1>Question 14: List total number of departments</h1><h2>Objective</h2><p>Find total departments in employee table.</p><h2>Query</h2><pre><code class="language-sql">SELECT COUNT(DISTINCT department_id) AS Total_Departments
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">DISTINCT</code> removes duplicate departments.</p></li></ul><hr><h1>Question 15: Find department with highest total salary paid</h1><h2>Objective</h2><p>Find department spending most on salaries.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
SUM(salary)
FROM employees
GROUP BY department_id
ORDER BY SUM(salary) DESC
FETCH FIRST 1 ROW ONLY;
</code></pre><h2>Explanation</h2><ul><li><p>Groups departments.</p></li><li><p>Sorts salary total in descending order.</p></li></ul><hr><h1>Question 16: Get number of employees hired each year</h1><h2>Objective</h2><p>Find hiring trend by year.</p><h2>Query</h2><pre><code class="language-sql">SELECT EXTRACT(YEAR FROM hire_date) AS Hire_Year,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY EXTRACT(YEAR FROM hire_date)
ORDER BY Hire_Year;
</code></pre><h2>Explanation</h2><ul><li><p>Extracts year from hire date.</p></li><li><p>Groups employee counts.</p></li></ul><hr><h1>Question 17: List departments where average salary &gt; 5000</h1><h2>Objective</h2><p>Find departments having high average salary.</p><h2>Query</h2><pre><code class="language-sql">SELECT department_id,
AVG(salary)
FROM employees
GROUP BY department_id
HAVING AVG(salary)&gt;5000;
</code></pre><h2>Explanation</h2><ul><li><p>Calculates average salary.</p></li><li><p>Filters averages above 5000.</p></li></ul><hr><h1>Question 18: Count employees with and without managers</h1><h2>Objective</h2><p>Count manager assignment status.</p><h2>Query</h2><pre><code class="language-sql">SELECT
COUNT(manager_id) AS With_Manager,
COUNT(*)-COUNT(manager_id) AS Without_Manager
FROM employees;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">COUNT(manager_id)</code> ignores NULL values.</p></li><li><p>Difference gives employees without manager.</p></li></ul><hr><h1>Question 19: Find number of employees hired in each month</h1><h2>Objective</h2><p>Analyze employee hiring month-wise.</p><h2>Query</h2><pre><code class="language-sql">SELECT EXTRACT(MONTH FROM hire_date) AS Hire_Month,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY EXTRACT(MONTH FROM hire_date)
ORDER BY Hire_Month;
</code></pre><h2>Explanation</h2><ul><li><p>Extracts month from hire date.</p></li><li><p>Counts employees month-wise.</p></li></ul><hr><h1>Question 20: Show employee count grouped by first letter of last name</h1><h2>Objective</h2><p>Group employees based on last name initials.</p><h2>Query</h2><pre><code class="language-sql">SELECT SUBSTR(last_name,1,1) AS Initial,
COUNT(*) AS Employee_Count
FROM employees
GROUP BY SUBSTR(last_name,1,1)
ORDER BY Initial;
</code></pre><h2>Explanation</h2><ul><li><p><code inline="">SUBSTR()</code> extracts first character.</p></li><li><p>Groups employees by initials.</p></li></ul><hr><h1>Important Notes</h1>
Function | Purpose
-- | --
COUNT() | Counts records
SUM() | Total values
AVG() | Average values
MAX() | Maximum value
MIN() | Minimum value
GROUP BY | Creates groups
HAVING | Filters grouped records
EXTRACT() | Extract date parts
SUBSTR() | Extract characters

<hr><h1>Interview Tips</h1><ul><li><p><code inline="">WHERE</code> works before grouping.</p></li><li><p><code inline="">HAVING</code> works after grouping.</p></li><li><p>Aggregate functions ignore NULL values except <code inline="">COUNT(*)</code>.</p></li><li><p><code inline="">DISTINCT</code> removes duplicate values.</p></li><li><p><code inline="">GROUP BY</code> is commonly used in reporting and DBA tasks.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>