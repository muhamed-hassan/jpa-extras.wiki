![548884958-e0f5bc06-7f5d-429c-b432-b6710991d493](https://github.com/user-attachments/assets/19f1ecb0-8d2a-4f16-bdf5-4865e9cd92f2)

***
***

# containers-of-paginated-data:

A library that works with large data sets using pagination technique.

### Installation instructions:

* use the children parent-poms of backend-component-parent-pom as a parent-pom based in your use case.

***

# jpa-extras:

A library to lower the development effort and let the team focus more on business code.

Can be used if you used this [parent-pom](https://github.com/muhamed-hassan/parent-pom-starters/blob/master/backend-component-parent-pom.xml) as a starter from your project.

### Example:

You can extend this class **BaseRepository** for any repository-class beside adding the required entity-type per repository using this form `BaseRepository<DbEntityName>`.

### Installation instructions:

* use the children parent-poms of backend-component-parent-pom as a parent-pom based in your use case.

* create a configuration java class to load the external configuration file as `@PropertySource("classpath:jpa-extras.properties")`.

***

# web-validators:

A library for validating the inputs made via the incoming HTTP request of a RESTful web service.

Can be used if you used this [parent-pom](https://github.com/muhamed-hassan/parent-pom-starters/blob/master/web-interface-component-parent-pom.xml) as a starter from your project.

### Example:

First of all, you have to build this [SQL script](https://github.com/muhamed-hassan/backend-libraries/wiki/sample%E2%80%90web%E2%80%90validators%E2%80%90settings%E2%80%90sql%E2%80%90script) that constructs the settings of validators for your web-models.

Later, you can extend this class **WebValidator** on building a new validator for your web-models.

### Installation instructions:

* create this file `spring.factories` under this directory **src\main\resources\META-INF**.
  - add this entry to it `org.springframework.boot.autoconfigure.EnableAutoConfiguration=lib.infrastructure.configurations.web_validators.ValidatorsLoader`.

* use the children parent-poms of web-interface-component-parent-pom as a parent-pom based in your use case.

* configure those annotations:
  - `@ComponentScan` to scan base packages of `app` and `lib`
  - `@EntityScan` to scan base packages of `app.persistence.entities` and `lib.persistence.entities.web_validators`

***

# web-transformers:

A library for transforming web-models into db-entities and vice versa.

### Example:

You can extend this class **WebTransformer** on building a new transformer.

### Installation instructions:

* create this file `spring.factories` under this directory **src\main\resources\META-INF**.
  - add this entry to it `org.springframework.boot.autoconfigure.EnableAutoConfiguration=lib.infrastructure.configurations.DateFormatSettings`.

* use the children parent-poms of web-interface-component-parent-pom as a parent-pom based in your use case.

* create a configuration java class to load the external configuration file as `@PropertySource("classpath:web-transformers.properties")`.