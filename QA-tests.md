### Requirements
Tests require Java 1.8 and Maven.

### Commands to run tests
To run tests use commands below.

If genesis file (genesis.json) is in main directory of esc:
```
mvn clean test -f pom-esc-qa.xml
```
In case of custom location of genesis file:
```
mvn clean test -f pom-esc-qa.xml -Dgenesis.file=PATH_TO_GENESIS_FILE
```