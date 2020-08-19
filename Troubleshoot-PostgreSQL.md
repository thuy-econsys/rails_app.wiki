### FATAL: role "user_name" does not exist

Make sure the role was created. First, login to the interactive PostgreSQL client for the `postgres` database and run `psql` command to list users `\du`:

```bash
$ psql -d postgres

postgres=# \du
                                   List of roles
   Role name |                         Attributes                         | Member of 
-------------+------------------------------------------------------------+-----------
 postgres    | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

Create your user/role with options of being able to create a database `CREATEDB`, login as a user `LOGIN`, and set the password `PASSWORD 'somepassword'`:
```bash
postgres=# CREATE ROLE user_name WITH CREATEDB LOGIN PASSWORD 'somepassword';
CREATE ROLE
postgres=# \du
                                   List of roles
   Role name |                         Attributes                         | Member of 
-------------+------------------------------------------------------------+-----------
 postgres    | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 user_name   | Create DB                                                  | {}
```

## References 
- [**psql** - PostgreSQL interactive terminal documentation](https://www.postgresql.org/docs/9.1/app-psql.html)