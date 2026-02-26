## Local Dev

1. Create an `application-local.properties`
```
spring.datasource.url=jdbc:postgresql://localhost:5432/zerogatage
spring.datasource.username=your_real_user
spring.datasource.password=your_real_password
```
2. Add to `.gitignore`file.

3. Commit the `application.properties` file with no real values
```
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
4. Activate the local profile when running locally in IntelliJ:

* Go to Run → Edit Configurations
* Find your Spring Boot run config
* Add in "Active profiles" field: local
