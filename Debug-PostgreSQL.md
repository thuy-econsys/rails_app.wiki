### FATAL: role "user_name" does not exist

If this is the first time and the `user_name` is your operating system user name _and_ you plan on using that name to access databases, you will need to create a postgres user/role for your OS name. To confirm that the role doesn't exist, login to the interactive PostgreSQL client as the `postgres` _OS superuser_, and run `psql` command to list users as well as user permissions `\du`:

```
$ sudo -u postgres psql
[sudo] password for user_name:
psql (12.3)
Type "help" for help.

postgres=# \du
                                     List of roles
   Role name |                         Attributes                         | Member of 
-------------+------------------------------------------------------------+-----------
 postgres    | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

Create your user/role with privileges of being able to create a database `CREATEDB`, login as a user `LOGIN`, and set the password `PASSWORD 'somepassword'`, replacing `user_name` and `'somepassword'` with the desired name for your user/role and your desired password, respectively:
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
An additional privilege that can be added to the user is `SUPERUSER`, but use that with caution.  

## References 
- [**psql** - PostgreSQL interactive terminal documentation](https://www.postgresql.org/docs/9.1/app-psql.html)