# Roles and Privileges

***

## Role Attributes

* **SUPERUSER/NOSUPERUSER**. A database superuser bypasses all permission checks. This is a dangerous privilege and should not be used carelessly; it is best to do most of your work as a role that is not a superuser. To create a new database superuser, use CREATE ROLE name SUPERUSER. You must do this as a role that is already a superuser.
* **CREATEDB/NOCREATEDB**. A role must be explicitly given permission to create databases (except for superusers, since those bypass all permission checks). To create such a role, use CREATE ROLE name CREATEDB.
* **CREATEROLE/NOCREATEROLE**. A role must be explicitly given permission to create more roles (except for superusers, since those bypass all permission checks). To create such a role, use CREATE ROLE name CREATEROLE. A role with CREATEROLE privilege can alter and drop other roles, too, as well as grant or revoke membership in them. However, to create, alter, drop, or change membership of a superuser role, superuser status is required; CREATEROLE is insufficient for that.
* **CREATEUSER/NOCREATEUSER**. (CREATE USER is equivalent to CREATE ROLE except that CREATE USER assumes LOGIN by default, while CREATE ROLE does not.).
* **LOGIN/NOLOGIN**.  roles that have the LOGIN attribute can be used as the initial role name for a database connection. A role with the LOGIN attribute can be considered the same as a "database user".
* **PASSWORD**. 
* **VALID UNTIL**. User expiry


_**Crear un usuario**_

`CREATE USER username PASSWORD 'password';`

_**Borrar un usuario**_

`DROP USER username;`

_**Asignar rol**_

`ALTER USER username WITH SUPERUSER;`

**_Cambiar contraseña a un usuario_**

`ALTER ROLE username WITH PASSWORD 'new_password';`

_**Asignar permisos**_

`GRANT ALL PRIVILEGES ON DATABASE databasename TO username;`

`GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE tablename TO username;`

`GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public  TO test;`

**_Quitar permisos_**

`REVOKE ALL PRIVILEGES ON TABLE tablename FROM username;`

`REVOKE ALL PRIVILEGES ON ALL TABLES IN SCHEMA public FROM test;`

**_Ver roles del servidor_**

`SELECT rolname FROM pg_roles;`

## Extra, Amazon RDS DB Instance. 

### Master User Account Privileges

When you create a new DB instance, the default master user that you use gets certain privileges for that DB instance. The following table shows the privileges the master user gets for each of the database engines. 

PostgreSQL
	

> CREATE ROLE, CREATE DB, PASSWORD VALID UNTIL INFINITY, CREATE EXTENSION, ALTER EXTENSION, DROP EXTENSION, CREATE TABLESPACE, ALTER < OBJECT> OWNER, CHECKPOINT, PG_CANCEL_BACKEND(), PG_TERMINATE_BACKEND(), SELECT PG_STAT_REPLICATION, EXECUTE PG_STAT_STATEMENTS_RESET(), OWN POSTGRES_FDW_HANDLER(), OWN POSTGRES_FDW_VALIDATOR(), OWN POSTGRES_FDW, EXECUTE PG_BUFFERCACHE_PAGES(), SELECT PG_BUFFERCACHE

RDS_SUPERUSER

***

### Replicate privileges of role rds_superuser

_**Crear un usuario**_

`CREATE USER test3 PASSWORD ‘test3’;`

_**Asignar permisos**_

`GRANT ALL PRIVILEGES ON DATABASE databasename TO test3;`

_**Asignar createdb, login y herencia**_

`ALTER ROLE test3 CREATEDB CREATEROLE INHERIT LOGIN;`

_**Asignar todos los privilegios sobre todas las tablas de un esquema.**_

`GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO test3;`

_**Asignar group role**_

`
GRANT rds_password TO test3;
GRANT rds_replication TO test3;
GRANT pg_signal_backend TO test3;
GRANT pg_monitor TO test3;`

**rds_password.** Roles that you use solely for password management.

**rds_replication.** Role, assigned to the master user by default, can be used to grant permissions to manipulate and stream data through logical slots.

**pg_signal_backend.** Send signals to other backends (eg: cancel query, terminate).

**pg_read_all_settings.** Read all configuration variables, even those normally visible only to superusers.

**pg_read_all_stats.** Read all pg_stat_* views and use various statistics related extensions, even those normally visible only to superusers.

**pg_stat_scan_tables.** Execute monitoring functions that may take ACCESS SHARE locks on tables, potentially for a long time.

**pg_monitor.** Read/execute various monitoring views and functions. This role is a member of pg_read_all_settings, pg_read_all_stats and pg_stat_scan_tables.


_**Asignar superuser**_

`GRANT rds_superuser TO test3;`

_**Si se requieren permisos dedicados sobre una tabla en especial**_

`GRANT SELECT, INSERT, DELETE, UPDATE ON TABLE ejemplo TO test3;`

### Replicate role rds_superuser

`CREATE ROLE rds_superuser;
--GRANT rds_password TO rds_superuser;
--GRANT rds_replication TO rds_superuser;
GRANT pg_signal_backend TO rds_superuser;
GRANT pg_monitor TO rds_superuser; 
ALTER ROLE rds_superuser2 CREATEDB CREATEROLE;`