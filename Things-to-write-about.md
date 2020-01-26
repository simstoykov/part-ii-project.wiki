## Connections in PostgreSQL
* PSQL has a limit on the number of open connections : org.postgresql.util.PSQLException: FATAL: sorry, too many clients already
* ```sql
  SHOW max_connections;
   max_connections 
  -----------------
   100
  (1 row)
  ```