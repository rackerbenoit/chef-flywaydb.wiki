## Do I need to bootstrap the MySQL to create a database?

If you use the `schemas` option and the schema doesn't exist, then the database will be created automatically by flyway for MySQL.

## How can I keep passwords secure?

Don't have valid passwords in conf file or leave them out altogether.  Pass sensitive values via params attribute and set sensitive to true to keep them from being outputted from chef-client run and written to conf file.

## How can I migrate multiple customers with Maven?

Through [Maven profiles](http://maven.apache.org/guides/introduction/introduction-to-profiles.html) or external config file (Default is flyway.properties in the same directory as the POM):

**External config example**
```ruby
mvn -Dflyway.configFile=custA.properties flyway:migrate
mvn -Dflyway.configFile=custB.properties flyway:migrate
```

So if your Maven project contained the following directory structure:
```
/src/main/resources/db/migration/core
/src/main/resources/db/migration/custA
/src/main/resources/db/migration/custB
```

Then your properties (in same location as POM) would look like the following where locations explicitly lists the paths.

_custA.properties_
```
flyway.user=myUser
flyway.password=mySecretPwd
flyway.schemas=custA
flyway.locations=db/migrate/core,db/migrate/custA
```

_custB.properties_
```
flyway.user=myUser
flyway.password=mySecretPwd
flyway.schemas=custB
flyway.locations=db/migrate/core,db/migrate/custB
```

See [Flyway Maven Plugin](http://flywaydb.org/documentation/maven/) for more details.