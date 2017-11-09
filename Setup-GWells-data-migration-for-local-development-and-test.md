# Overview
The architecture for the migration strategy depends on two databases: the legacy wells database, and the noel gwells database. The gwells database is configured with a foreign data wrapper to access the legacy wells database. A series of scripts are run on the novel gwells database to continually migrate the structure of the database over the progression of development. The data is reloaded periodically depending on development or testing needs. It is important to note that the gwells database consists of two distinct sets of objects which share the public schema - the application native tables which are prefixed by gwells_ and the framework tables which have different prefixes including django_ and auth_.

# Setup Process

For the setup process, it may be beneficial to use virtual environments and environment variables. The instructions below are written with the assumption that environment variables exists in the current context.

## 1. Create novel and legacy POSTGRES users and databases

    --> connect to the postgres database as a superuser
    psql -U${POSTGRES_SUPERUSER} -dpostgres

    --> create the novel user and the novel database
    CREATE USER ${DATABASE_USER} WITH createdb;
    CREATE DATABASE ${DATABASE_NAME} WITH owner=${DATABASE_USER};

    --> create the legacy user and legacy database
    CREATE USER ${LEGACY_DATABASE_USER} WITH createdb;
    CREATE DATABASE ${LEGACY_DATABASE_NAME} WITH owner=${LEGACY_DATABASE_USER};

2. Configure template1 with inheritable extensions.
The pgcrypto extension is required to create uuids. The postgres_fdw extension is required to create the foreign data wrapper extension that allows the novel database to extract data from the legacy database. The postgres_fdw could be installed in the novel database only rather than in template1, but this approach simplifies scripting.

    --> connect to the postgres database as a superuser
    psql -U${POSTGRES_SUPERUSER} -dpostgres

    --> create extensions 
    CREATE EXTENSION pgcrypto
    CREATE EXTENSION postgres_fdw

3. Restore the legacy database from a database dump

pg_restore --dbname postgresql://${LEGACY_DATABASE_USER}:${LEGACY_DATABASE_USER_PASSWORD}@127.0.0.1:5432/${LEGACY_DATABASE_NAME} --no-owner --no-privileges ${LEGACY_DATABASE_DUMP_LOCATION}