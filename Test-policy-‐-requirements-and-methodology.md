# Testing Policy – Requirements and Methodology

## 1. Context and Objectives

This testing policy defines the **requirements, methods, and tools** implemented to ensure the **quality, stability, and maintainability** of the project. It is part of an approach aimed at:

* limiting functional regressions,
* securing code evolutions,
* facilitating collaboration within the team,
* enabling the project to be taken over by another team.

This testing policy is adapted to the constraints of a Unity project and evolves alongside it.

---

## 2. Objectives of the Testing Policy

The main objectives are to:

* Verify the correct behavior of existing features after each change
* Detect errors as early as possible in the development cycle
* Ensure build stability before each delivery
* Maintain a consistent quality baseline throughout the project

---

## 3. Adopted Testing Strategy

The testing strategy is based on a **combination of automated tests and manual tests**, depending on the nature of the features to be validated.

### 3.1 Unit Tests

When relevant, **unit tests** are implemented using the **Unity Test Framework**.

These tests make it possible to:

* validate isolated business logic,
* verify the expected behavior of functions or independent systems,
* quickly detect regressions caused by code changes.

Unit tests are prioritized whenever components are sufficiently decoupled to allow automated testing.

---

### 3.2 Manual Functional Tests

Some features—particularly those dependent on the engine, the user interface, or networking—are not always suitable for automated testing.

In these cases, **manual functional tests** are carried out to:

* validate the correct execution of gameplay scenarios,
* verify the user experience,
* ensure the stability of gameplay and multiplayer features.

These tests are performed at key stages of development and before each release.

---

## 4. Development Organization and Error Prevention

### 4.1 Branch Management

To limit conflicts and instabilities, the project follows an organization based on:

* **feature branches**,
* a protected main branch.

This structure allows ongoing developments to be isolated and limits their impact on the main codebase.

---

### 4.2 Pull Requests and Validation Criteria

Any integration into the main branch is done through a **Pull Request**.

Each Pull Request must meet specific criteria, including:

* no merge conflicts,
* compliance with code conventions,
* functional validation of added or modified features.

**Checklists** are used to ensure that these criteria are met before merging.

---

## 5. Continuous Integration and Delivery

### 5.1 Continuous Integration (CI)

A **CI/CD pipeline** is used on GitHub to automate several checks:

* Unity project compilation,
* verification of successful builds,
* detection of blocking errors before integration into the main branch.

These checks are executed:

* during Pull Requests targeting the main branch,
* during release preparation.

---

### 5.2 Delivery and Builds

During releases, the CI/CD pipeline also allows:

* automatic generation of the Unity build,
* creation of the game installer,
* verification that the delivered version is functional and reproducible.

This automation reduces human error and ensures consistency across deliveries.

---

## 6. Sustainability and Continuous Improvement

This testing policy is designed as an **evolving document**.

It can be adapted based on:

* project evolution,
* the introduction of new tools,
* increasing game complexity.

The goal is to maintain a consistent level of quality while remaining compatible with production constraints and team resources.

---

## 7. Conclusion

This testing policy structures the project’s validation practices by combining automated tests, manual tests, and collaboration best practices. It forms an essential foundation for ensuring the quality, stability, and long-term sustainability of the solution.