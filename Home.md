***

# How to use it:

* Clone the repository

* Run `mvn clean install`

* Add this to your **pom.xml** to be used in your project as a 3rd party library
  - ```
    <dependency>
        <groupId>lib</groupId>
        <artifactId>jpa-extras</artifactId>
        <version>1.0</version>
    </dependency>
    ```
  - Extend this class [BaseRepository](https://github.com/muhamed-hassan/jpa-extras/blob/master/src/main/java/lib/persistence/repositories/BaseRepository.java) for any repository-class beside adding the required entity-type per repository
