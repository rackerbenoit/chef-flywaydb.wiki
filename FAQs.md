## Do you need to bootstrap the MySQL database?

If you use the `schemas` option and the schema doesn't exist, then the database will be created automatically by flyway.

## How can I migrate multiple customers with Maven?

Yes, through Maven [profiles](http://maven.apache.org/guides/introduction/introduction-to-profiles.html) or external config file:

**External config example**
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
flyway.locations=db/migrate/core,db/migrate/custA
```

custB.properties
```
flyway.user=myUser
flyway.password=mySecretPwd
flyway.schemas=custB
flyway.locations=db/migrate/core,db/migrate/custB
```

See [Maven Plugin](http://flywaydb.org/documentation/maven/) for more details.