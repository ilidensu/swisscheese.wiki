Command
listagg to aggregate all the results based on grouping of the rows for that particular column

    select
       deptno,
       listagg (ename, ',') 
    WITHIN GROUP 
    (ORDER BY ename) enames
    FROM 
       emp
    GROUP BY 
       deptno
    / 

        DEPTNO ENAMES                                            
     ---------- --------------------------------------------------
        10 CLARK,KING,MILLER                                 
        20 ADAMS,FORD,JONES,SCOTT,SMITH                
        30 ALLEN,BLAKE,JAMES,MARTIN,TURNER,WARD 






http://www.dba-oracle.com/t_sql_within_group.htm


If you are using PEOPLECODE to call sql via the SQLExec() function, do not use ';' inside the string of the sql_query

    SQLExec('DROP TRIGGER Trigger_name'); // No Error
    SQLExec('DROP TRIGGER Trigger_Name;'); // Error
