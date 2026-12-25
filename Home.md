![548884958-e0f5bc06-7f5d-429c-b432-b6710991d493](https://github.com/user-attachments/assets/19f1ecb0-8d2a-4f16-bdf5-4865e9cd92f2)

***
***

# jpa-extras:

Can be used if you used this [parent-pom](https://github.com/muhamed-hassan/parent-pom-starters/blob/master/backend-component-parent-pom.xml) as a starter from your project.

### Example:

You can extend this class [BaseRepository]() for any repository-class beside adding the required entity-type per repository using this form `BaseRepository<DbEntityName>`.

***

# web-validators:

Can be used if you used this [parent-pom](https://github.com/muhamed-hassan/parent-pom-starters/blob/master/web-interface-component-parent-pom.xml) as a starter from your project.

### Example:

First of all, you have to build this [SQL script]() that constructs the settings of validators for your web-models.

Later, you can extend this class `WebValidator` when a build a new validator for your web-models.
