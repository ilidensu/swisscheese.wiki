Keeping track of all the rules I encountered designing a program and keep track of what is the limitations of the design software and coding. 

PLSQL
==========================================
1. In PLSQL block, columns of select statements must be assigned to variables (unable to select *)
2. Does not allow for standard sql statements with dynamic variables in a plsql block. It must use EXECUTE IMMEDIATE to execute that dynamic sql statement
3. Really important to only use Single Quotes (') for encasing values
4. For any EXECUTE IMMEDIATE, use two single quotes to escape the single quote character ('')





--------------------------------------------------
SQL
==========================================



--------------------------------------------------
Peoplecode
==========================================
1. SQLExec() function can only return 1 row from any sql statement


--------------------------------------------------
Peoplesoft Application Engine 
==========================================
1. **SQL Actions** can only run 1 sql statement (Option is to use %EXECUTE with '/' end of line character
1. **SQL Actions** does not work with %tables if the table is a variable as it only recognizes the unquoted table name. Any quotes will lead to errors. Any non-table names will lead to errors. 



---------------------------------------------------------
References:

[https://docs.oracle.com/cd/E66686_01/pt855pbr1/eng/pt/tpcl/task_Meta-SQLPlacementConsiderations-073bd5.html](https://docs.oracle.com/cd/E66686_01/pt855pbr1/eng/pt/tpcl/task_Meta-SQLPlacementConsiderations-073bd5.html)

