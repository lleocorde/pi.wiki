`\l` *or* `\list` - list databases  
`\dt` - list tables  
`\dn` - list schemas  
`SHOW search_path;` - display current schema  
`SET search_path to myschema, public;` - set schema(s)  
`$ find ./*.sql -exec psql -U _user_ -d _database_ -f {} \;` - execute all sql files in directory
[running .sql files](https://superuser.com/questions/701415/how-do-i-execute-run-a-sql-file-in-postgresql-9-2-6-centos)  
[full doc on meta commands](https://www.postgresql.org/docs/11/app-psql.html)