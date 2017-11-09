# Overview
The architecture for the migration strategy depends on two databases: the legacy wells database, and the novel gwells database. The gwells database is configured with a foreign data wrapper to access the legacy wells database. A series of scripts are run on the novel gwells database to continually migrate the structure of the database over the progression of development. The data is reloaded periodically depending on development or testing needs. It is important to note that the gwells database consists of two distinct sets of objects which share the public schema - the application native tables which are prefixed by gwells_ and the framework tables which have different prefixes including django_ and auth_.

# Setup Process

For the setup process, it may be beneficial to use virtual environments and environment variables. The instructions below are written with the assumption that environment variables exists in the current context.

## 1. Create novel and legacy POSTGRES users and databases

    //connect to the postgres database as a superuser
    psql -U${POSTGRES_SUPERUSER} -dpostgres

    --> create the novel user and the novel database
    CREATE USER ${DATABASE_USER} WITH createdb;
    CREATE DATABASE ${DATABASE_NAME} WITH owner=${DATABASE_USER};

    --> create the legacy user and legacy database
    CREATE USER ${LEGACY_DATABASE_USER} WITH createdb;
    CREATE DATABASE ${LEGACY_DATABASE_NAME} WITH owner=${LEGACY_DATABASE_USER};

## 2. Configure template1 with inheritable extensions.
The pgcrypto extension is required to create uuids. The postgres_fdw extension is required to create the foreign data wrapper extension that allows the novel database to extract data from the legacy database. The postgres_fdw could be installed in the novel database only rather than in template1, but this approach simplifies scripting.

    //connect to the postgres database as a superuser
    psql -U${POSTGRES_SUPERUSER} -dpostgres

    --> create extensions 
    CREATE EXTENSION pgcrypto
    CREATE EXTENSION postgres_fdw

## 3. Restore the legacy database from a database dump
    //restore the legacy database
    pg_restore --dbname postgresql://${LEGACY_DATABASE_USER}:${LEGACY_DATABASE_USER_PASSWORD}@127.0.0.1:5432/${LEGACY_DATABASE_NAME} --no-owner --no-privileges ${LEGACY_DATABASE_DUMP_LOCATION}

## 4. Add the foreign data wrapper to the novel database
    //connect to psql
    psql -U${DATABASE_USER} -d${DATABASE_NAME}
    -->create the foreign data wrapper
    DROP SERVER IF EXISTS ${LEGACY_DATABASE_NAME} CASCADE;
    CREATE SERVER ${LEGACY_DATABASE_NAME} FOREIGN DATA WRAPPER postgres_fdw OPTIONS (host 'localhost', dbname 'wells');
    DROP USER MAPPING IF EXISTS FOR public SERVER ${LEGACY_DATABASE_NAME};
    CREATE USER MAPPING FOR PUBLIC SERVER ${LEGACY_DATABASE_NAME} OPTIONS (user '${LEGACY_DATABASE_USER}', password '${LEGACY_DATABASE_USER_PASSWORD}');
    IMPORT FOREIGN SCHEMA ${LEGACY_DATABASE_NAME} FROM SERVER ${LEGACY_DATABASE_NAME} INTO ${LEGACY_SCHEMA};
    GRANT USAGE ON SCHEMA ${LEGACY_SCHEMA_NAME} TO ${DATABASE_USER};
    GRANT SELECT ON ALL TABLES IN SCHEMA ${LEGACY_SCHEMA} TO ${DATABASE_USER};
    GRANT USAGE ON FOREIGN SERVER ${LEGACY_DATABASE_NAME} TO ${DATABASE_USER};