[(Russian version here...)](https://habr.com/ru/post/447746/)

Let's consider following questions:
1. How to store a dump of a database structure in a version control system (VCS)
1. How to track changes in a database structure after saving the dump
1. How to transfer changes in the database structure to other environments without conflicts and giant migration files
1. How to adjust the process of parallel work on a project of several developers
1. How to safely deploy a large number of changes in the database structure to a production environment

> SchemaKeeper is designed for working with stored procedures written in PL/pgSQL. Using with other languages may be less effective or impossible.
 
## How to store a dump of database structure in a VCS

The [schema-keeper](https://packagist.org/packages/schema-keeper/schema-keeper) library provides the [saveDump](https://github.com/dmytro-demchyna/schema-keeper/blob/master/README.md#savedump) function, which saves the structure of objects from the database as separate text files. Result &mdash; a directory containing the database structure divided into grouped files that are easy to add to the VCS.

Let's consider the conversion of objects to files with a few examples:

Object type         | Schema         | Name                                     | Relative file path
--------------------|----------------|------------------------------------------|--------------------------------------------
Table               | public         | accounts                                 | ./public/tables/accounts.txt
Stored procedure    | public         | auth(hash bigint)                        | ./public/functions/auth(int8).sql
View                | booking        | tariffs                                  | ./booking/views/tariffs.txt

As can be seen from the table above, the path to the file stores information about the type, scheme and name of the object. This approach makes easier a navigation through the dump and code review of changes.

File content is a textual representation of the structure of the specific database object. For example, for stored procedures, the contents of the file will be the complete definition of the stored procedure, starting with the `CREATE OR REPLACE FUNCTION` block.

## How to track changes in a database structure after saving the dump

Having saved the dump of the current database structure in VCS, we are able to check whether changes have been made to the database structure after creating the dump. The SchemaKeeper provides a function [verifyDump](https://github.com/dmytro-demchyna/schema-keeper/blob/master/README.md#verifydump) for detecting changes in the database structure, which returns information about differences without side effects.

An alternative way to check is to call the `saveDump` function again, specifying the same directory, and check for changes in the VCS. Since the objects from the database are stored in separate files, the VCS will show only the changed objects. The main disadvantage of this method is the need to overwrite files to see the changes.

## How to transfer changes in the database structure to other environments without conflicts and giant migration files

Thanks to the [deployDump](https://github.com/dmytro-demchyna/schema-keeper/blob/master/README.md#deploydump) function, the source code of stored procedures is edited in the same way as the rest of the application source code. Modification of the stored procedure occurs by making changes to the corresponding file, which is automatically reflected in the version control system.

For example, to create a new stored procedure in the public schema, just create a new file with the `.sql` extension in the `public/functions` directory, place the source code of the stored procedure in it, including the `CREATE OR REPLACE FUNCTION` block, then call the `deployDump` function. Similarly, the change and removal of the stored procedure. Thus, the code simultaneously enters both the VCS and the database.

If an error appears in the source code of the stored procedure, the `deployDump` fails, throwing an exception. The mismatch of stored procedures between the dump and the current database is not possible when using `deployDump`.

> When creating a new stored procedure, there is no need to manually enter the correct file name. It is enough that the file has the extension `.sql`. The correct name can be obtained from the return value of the `deployDump` function, and used to rename the file.

`deployDump` changes the parameters of the function or the return type without additional actions, while with the classical approach it would be necessary to first perform `DROP FUNCTION`, and only then `CREATE OR REPLACE FUNCTION`.

Unfortunately, in some situations deployDump is not able to automatically apply changes. For example, if a trigger function is deleted that is used by at least one trigger. Such situations are solved manually with the help of migration files.

If the SchemaKeeper is responsible for transferring changes in stored procedures, then the migration files are used to transfer the remaining changes in the structure. For example, [doctrine/migrations](https://packagist.org/packages/doctrine/migrations) will do.

Migrations must be applied before `deployDump` starts to make changes to the structure and resolve possible problem situations.

Working with migrations will be described in more detail in the following sections.

## How to adjust the process of parallel work on a project of several developers

Let's create a script for full initialization of the database, which the developers run on local machines in order to bring the structure of the local databases into conformity with the dump stored in the VCS. We divide the local database initialization into 3 steps:
1. Import a file with a basic structure, which will be called, for example, `base.sql`
1. Migration application
1. Calling `deployDump`

> `base.sql` is the starting point, over which migrations are applied and `deployDump` is performed, that is, `base.sql + migrations + deployDump = actual database structure`. `base.sql` is used exclusively when initializing a database from scratch. Such file is formed using [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html).

Let's call the full database initialization script `refresh.sh`. Workflow looks like this:
1. Developer runs `refresh.sh` in his environment and gets the current database structure
1. Developer begins work on the task, modifying the local database to the needs of the new functionality (`ALTER TABLE ... ADD COLUMN`, etc.)
1. After completing the task, the developer calls the `saveDump` function to commit the changes made to the database to the VCS
1. Developer restarts `refresh.sh`, then `verifyDump`, which now shows a list of changes to include in the migration
1. Developer transfers the entire structure change to the migration file, launches again `refresh.sh` and` verifyDump`, and, if the migration is done correctly, `verifyDump` will show no difference between the local database and the saved dump

The process described above is compatible with `gitflow` principles. Each branch in the VCS contains its own dump version, and when the branches are merged, the dumps are merged. Mergers are performed without additional actions, but if changes were made in the branches, for example, in the same table, a conflict is possible.

Consider a conflict situation on the example of the *develop* branch, from which *branch1* and *branch2* are branched, which do not conflict with *develop*, but conflict with each other. The goal is to merge *branch1* and *branch2* into develop. For this case, it is recommended that you first merge *branch1* into *develop*, and then merge *develop* into *branch2*, while resolving conflicts in *branch2*, and then merge *branch2* into *develop*. At the stage of conflict resolution, you may have to correct the migration file in *branch2* to match the final dump, which included the merge results.

## How to safely deploy a large number of changes in the database structure to a production environment

The presence in the VCS dump of the current database structure allows you to check the production base for exact correspondence to the required structure. This ensures that all the changes that the developers intended are transferred to the production-base.

Since the PostgreSQL [DDL](https://www.postgresql.org/docs/current/ddl.html) is [transactional](https://wiki.postgresql.org/wiki/Transactional_DDL_in_PostgreSQL:_A_Competitive_Analysis), it is recommended that you follow the following deployment order so that, in case of an unforeseen error, it is “painless” to perform `ROLLBACK`:
1. Start transaction
1. Complete all migrations in a transaction
1. In the same transaction, perform `deployDump`
1. Without completing the transaction, perform `verifyDump`. If there are no errors, execute `COMMIT`. If there are errors, execute `ROLLBACK`