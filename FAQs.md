# FAQs

## Do you need to bootstrap the MySQL database?

If you use the `schemas` option and the schema doesn't exist, then the database will be created automatically by flyway.

## How can I migrate multiple customers with Maven?

Through an external config file:

```ruby
mvn -Dflyway.configFile=custA.properties flyway:migrate
mvn -Dflyway.configFile=custB.properties flyway:migrate
```
Default is flyway.properties in the same directory as the POM.

custA.properties
```
flyway.user=myUser
flyway.password=mySecretPwd
flyway.schemas=custA
flyway.locations=db/migrate/common,db/migrate/custA
```

custB.properties
```
flyway.user=myUser
flyway.password=mySecretPwd
flyway.schemas=custB
flyway.locations=db/migrate/common,db/migrate/custB
```
