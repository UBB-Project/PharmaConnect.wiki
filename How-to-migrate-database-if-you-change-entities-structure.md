# Database Migration Guide (Spring Boot + Flyway)

------------------------------------------------------------

### Overview
Every database change (new table, column, constraint, etc.) is written as a migration file.  
When the application starts, Flyway checks which migrations have already been applied and runs any new ones in order.

Migrations ensure everyone’s database schema stays in sync with the code — locally, in staging, and in production.

------------------------------------------------------------

### Migration Files Location
All migration scripts live in:

src/main/resources/db/migration/

Example:
db/migration/
 ├── V1__create_tables.sql
 ├── V2__add_user_email.sql
 ├── V3__rename_username_to_login.sql

------------------------------------------------------------

### Naming Convention
Each file must follow this naming pattern:

V<version>__<description>.sql

V = Version prefix (required)
<version> = Sequential number (no duplicates, e.g. 1, 2, 3...)
__ = Double underscore separator
<description> = Short explanation (use underscores instead of spaces)

Example:
V4__add_orders_table.sql

------------------------------------------------------------

### How to Create a Migration
When you change an entity (for example, add a field in a JPA class):

Step 1 — Identify what changes in the database

Example:
    // Added a new field
    private String email;

That means you’ll need to add a new column to the table.

------------------------------------------------------------

Step 2 — Create a new migration file
In:
    src/main/resources/db/migration

Create a new file with the next version number:
    V5__add_email_to_users.sql

------------------------------------------------------------

Step 3 — Write SQL for the change
Example SQL:
    ALTER TABLE users ADD COLUMN email VARCHAR(255);

If you’re modifying data (not just schema), you can include UPDATE or INSERT statements too.

------------------------------------------------------------

### Important
If you run the program and any database element is not according to the expected schema,
the program will crash at startup.

Flyway ensures schema consistency — migrations must always match the current entity structure.


