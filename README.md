# tenant-user-service

## How to run

You need Java 25 and Postgres.app running on port 5432.

Create the database user and databases, once:

```
psql -c "CREATE USER app WITH PASSWORD 'local_dev_only';"
psql -c "CREATE DATABASE tenant_users OWNER app;"
psql -c "CREATE DATABASE tenant_users_test OWNER app;"
```

Start the app:

```
./mvnw spring-boot:run
```

Check it in a second terminal. The status should be UP:

```
curl http://localhost:8080/actuator/health
```
