Welcome to the map-projects-team-6 wiki!


# Database creation

postgres=# CREATE DATABASE testdb;

CREATE DATABASE

postgres=# CREATE USER USER_NAME WITH password 's$cret';

CREATE ROLE

postgres=# GRANT ALL ON DATABASE testdb TO USER_NAME;

GRANT

postgres=# \c testdb

testdb=# REVOKE ALL ON SCHEMA public FROM public;

REVOKE

testdb=# GRANT ALL ON SCHEMA public TO USER_NAME;

GRANT

testdb=# \q

# Default application user login and password

Login: admin

Password: nimda