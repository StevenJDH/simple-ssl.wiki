#### What does this library do?
<details open>
<summary><b>Answer</b></summary>

Simple SSL is a lightweight library to easily create SSLContext instances from KeyStore and PEM files with different formats to enable secure communication between a client and a server.
</details>

#### What programming language does this use?
<details>
<summary><b>Answer</b></summary>

The library was built using Java 17x on Temurin OpenJDK (was AdoptOpenJDK) in Netbeans 13x using Maven 3.8.1.
</details>

#### Why are the integration tests not reflected in SonarCloud?
<details>
<summary><b>Answer</b></summary>

SonarCloud dropped support for test types, and consolidated them together. As a result, based on [this thread](https://stackoverflow.com/questions/44153853/integration-tests-count-ignored-in-coverage-measures) and the references that follow, the integration test count is not shown, but they are reflected in the test coverage result. See [SONAR-8326](https://jira.sonarsource.com/browse/SONAR-8326), [SONAR-8281](https://jira.sonarsource.com/browse/SONAR-8281), and [Consolidated coverage section](https://blog.sonarsource.com/sonarqube-6-2-in-screenshots) for additional references.
</details>