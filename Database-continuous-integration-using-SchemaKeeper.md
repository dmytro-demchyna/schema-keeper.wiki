## How to develop a database in a team

Let's create a database initialization script that developers can execute on their local machines to set a structure of a local databases into conformity with a dump stored in the VCS. The local database initialization is divided into 3 steps:
1. Import a file with a basic structure `base.sql`
1. Apply migrations
1. Call `deploy`

> `base.sql` is the starting point, over which migrations are applied and `deploy` is performed. `base.sql + migrations + deploy = actual database structure`. `base.sql` is used exclusively when initializing a database from scratch. Such file can be formed formed using [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html). 

Suppose we have full database initialization script `refresh.sh`. A developer local workflow looks like this:
1. Run `refresh.sh` in local environment and initialize an actual database structure
1. Begin work on a task, modify the local database according to needs of the task (`ALTER TABLE ... ADD COLUMN`, etc.)
1. When the task is completed, call the `save` function to reflect changes from database into files
1. Run the `refresh.sh` again, then the `verify` that now shows a list of changes to include in a migration
1. Transfer structure changes to a migration file, run the `refresh.sh` and the `verify` one more time, and, if the migration is applied correctly, the `verify` will show no differences between local database and the saved one