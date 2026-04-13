**********************************************************_Welcome to the USER-MANAGEMENT wiki!_**********************************************************

USER - A user in Oracle Database is an account that allows a person or application to connect to the database and access resources based on assigned roles and privileges.

SCHEMA - A schema in Oracle Database is a logical collection of database objects (like tables, views, indexes) owned by a user. A schema is automatically created when a user is created.

QUOTA - A quota in Oracle Database is the amount of space allocated to a user in a specific tablespace for storing database objects.

Privileges - in Oracle Database are permissions given to users to perform actions. There are two types: System privileges and Object privileges.”

             🔹 Types
                **System Privileges** → Allow users to perform actions on the database
                Examples: CREATE SESSION, CREATE TABLE, CREATE VIEW, CREATE INDEX
                **Object Privileges** → Allow users to perform actions on specific objects
                Examples: SELECT, INSERT, UPDATE, DELETE

                              ** Difference between WITH GRANT OPTION and WITH ADMIN OPTION in Oracle Database:**

WITH GRANT OPTION → Used for object privileges
👉 User can give object privileges (like SELECT, INSERT on a table) to others.
WITH ADMIN OPTION → Used for system privileges and roles
👉 User can give system privileges/roles (like CREATE TABLE, CREATE SESSION) to others.

**ROLE **- A role in Oracle Database is a group of privileges that can be given to users.

**PROFILE -** A profile in Oracle Database is a set of limits that controls a user’s access and resource usage in the database.

**LOCKED**

“Locked means the user account is disabled and cannot log in to the database.”

**EXPIRED**

“Expired means the password is no longer valid and the user must change it at next login.”

**GRACE TIME**

“Grace time is the limited period after password expiry during which the user can still log in but must change the password.”

