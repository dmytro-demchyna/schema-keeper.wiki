[(Russian version here...)](https://habr.com/ru/post/447746/)
 
## How to manage parallel work in a project with several developers

Let's create a script for full initialization of the database, which the developers run on local machines in order to bring the structure of the local databases into conformity with the dump stored in the VCS. The local database initialization is divided into 3 steps:
1. Import a file with a basic structure. Let's call it, for example, `base.sql`
1. Apply migrations
1. Call `deployDump`

> `base.sql` is the starting point, over which migrations are applied and `deployDump` is performed, that is, `base.sql + migrations + deployDump = actual database structure`. `base.sql` is used exclusively when initializing a database from scratch. Such file is formed using [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html).

Suppose we have full database initialization script, which named `refresh.sh`. Developer workflow looks like this:
1. Run `refresh.sh` in working environment and get current database structure
1. Begin work on the task, modify local database according to the needs of new functionality (`ALTER TABLE ... ADD COLUMN`, etc.)
1. After task is finished, call the `saveDump` function, so changes from database are reflected in the files, managed by VCS
1. Run `refresh.sh` again, then `verifyDump`, which now shows a list of changes to include in a migration
1. Transfer structure changes to migration file, run `refresh.sh` and `verifyDump` one more time, and, if the migration is done correctly, `verifyDump` will show no differences between local database and the saved dump

The process described above is compatible with `gitflow` principles. Each branch in the VCS contains its own dump version, and when the branches are merged, the dumps are merged. Mergers are performed without additional actions, but if changes were made in the branches, for example, in the same table, a conflict is possible.

Consider a conflict situation on the example of the *develop* branch, from which *branch1* and *branch2* are branched, which do not conflict with *develop*, but conflict with each other. The goal is to merge *branch1* and *branch2* into develop. For this case, it is recommended that you first merge *branch1* into *develop*, and then merge *develop* into *branch2*, while resolving conflicts in *branch2*, and then merge *branch2* into *develop*. At the stage of conflict resolution, you may have to correct the migration file in *branch2* to match the final dump, which included the merge results.

## How to safely deploy a large number of changes in the database structure to a production environment

The presence in the VCS dump of the current database structure allows you to check the production base for exact correspondence to the required structure. This ensures that only intended changes are transferred to the production-base.

Since the PostgreSQL [DDL](https://www.postgresql.org/docs/current/ddl.html) is [transactional](https://wiki.postgresql.org/wiki/Transactional_DDL_in_PostgreSQL:_A_Competitive_Analysis), it is recommended that you follow the following deployment order so that, in case of an unforeseen error, it is “painless” to perform `ROLLBACK`:
1. Start transaction
1. Complete all migrations in a transaction
1. In the same transaction, perform `deployDump`
1. Without completing the transaction, perform `verifyDump`. If there are no errors, execute `COMMIT`. If there are errors, execute `ROLLBACK`