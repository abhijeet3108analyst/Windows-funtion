# Windows-funtion

-- Aggregate funtions

select * from agg_function;

select *,sum(salary) over(partition by department order by department) as sum_salary from agg_function;

select *,count(salary) over(partition by department order by department) as result from agg_function;

select *,max(salary) over(partition by department order by department) as result from agg_function;

select *,min(salary) over(partition by department order by department) as result from agg_function;

select *,avg(salary) over(partition by department order by department) as result from agg_function;

-- ranking funtions

select *, rank() over(order by department) as 'rank_result' from employees;

-- dense_rank()

select *, dense_rank() over(order by department) as 'rank_result' from employees ;

-- row number()

select *, row_number() over(order by department) as 'rank_result' from employees;

-- Analytical window function 

select *, percent_rank() over(order by sales) as percent_rank_result from percent_cume;

select *, cume_dist() over(order by id) as percent_rank_result from percent_cume ;
