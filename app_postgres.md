# PostgreSQL

## Info
- database != schema (http://blog.hagander.net/archives/68-Database-or-schema.html)
- Query across databases aren't allowed (for schemas these are allowed)
- connect: `psql --username=postgres`
  - use specific db: `\connect <dbname>`
  - list all dbs: `\l`
  - list all tables: `\dt`
  - list all schemas: `select * from information_schema.schemata;`

## Simple DB
```
CREATE DATABASE mydb;

\connect mydb

CREATE SCHEMA myschema;

CREATE TABLE myschema.persons (
  id int PRIMARY KEY,
  firstname varchar(255),
  lastname varchar(255)
);

INSERT INTO myschema.persons (id, firstname, lastname) VALUES(0, 'FirstName_User0', 'LastName_User0');
INSERT INTO myschema.persons (id, firstname, lastname) VALUES(1, 'FirstName_User1', 'LastName_User1');
INSERT INTO myschema.persons (id, firstname, lastname) VALUES(2, 'FirstName_User2', 'LastName_User2');
INSERT INTO myschema.persons (id, firstname, lastname) VALUES(3, 'FirstName_User3', 'LastName_User3');
```