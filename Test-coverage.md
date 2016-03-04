Even though this library is at an early stage, we've gotten decent unit and integration coverage, here are the highlights:

#### Unit Tests
to run the tests please type the following (on mac/linux):
```sh
./gradlew toggle:testDebug
```

**Coverage**
- Unit test coverage for Toggle.java
- Unit test coverage for the rule matching engine

####Integration tests
to run the tests please type the following (on mac/linux):
```sh
./gradlew toggle-sample:installDebugAndroidTest
```
**Coverage**
- Integration tests (using Espresso) for the basic setConfig (cached, local and network) and feature check methods. These tests can be found in the sample project.

####Todo
- unit tests for memcache
- unit tests for file and rule metadata
- unit test the okhttp implementation
- instrument test the okhttp implementation