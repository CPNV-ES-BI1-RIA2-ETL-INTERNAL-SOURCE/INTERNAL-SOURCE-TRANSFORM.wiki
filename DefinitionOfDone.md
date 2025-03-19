# Definition of Done
## Global
- Respect the [Global Definition of Done](https://cpnv-es-ngy.gitbook.io/bi1-backlog/projet/definition-of-done).

---

## When the sprint start
### Branching Workflow
- Ensure that the team understands and agrees on the **Gitflow Workflow**:
  - Branches follow the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). With two clarifications :
    - If a new version of develop is released, you can rebase (preferred over merge to keep working tree clean) your feature branch on it.
    - To minimize merge conflicts, it's allowed to take another feature branch in your own (generally for features that are almost finished or under review). BUT you MUST have merged the parent branch on develop before proposing a pull request on the feature that depends on it.
  - Feature branches are named in **snake_case**: `feature/<feature_branch>`.
  - A feature branch corresponds to a **single task or story**. Refactors or fixes related to the feature should be done on the same branch.
  - Global refactors impacting the entire project can be done directly on the `develop` branch.

### Development Practices
- Agree on **coding standards**:
  - Code must respect [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions).
  - Classes used by others must provide an **interface** to facilitate dependency injection and mocking (except for simple utilities or structures with no logic).

### Conception
- Ensure that **class diagrams** are up to date and reflect the current state of the project.
- External dependencies (at least the important ones) must be included in the class diagram.
- Class diagrams should follow **UML standards** and not be tied to a specific programming language.

---

## In development
### Development Practices
- Log **crucial information** (e.g., exceptions) using a logger.
  - Exceptions rethrown must **preserve the original stack trace and message**.

### Tests
- Default to **behavior-driven development (BDD)**. Test behavior rather than implementation details.
  - If a unit test does not follow BDD principles, the choice must be **justified**.
- Use **assertions in the setup phase** to ensure tests fail early and for the correct reasons.

### Branching Workflow
- Ensure that **branch and commit strategies** are followed:
  - Use **Conventional Commits** with the correct prefix verb.
  - Delete old feature branches (local and remote) after merging.

### When finishing a feature
#### Branching Workflow
- Before merging code into `develop`, ensure it is **reviewed and approved** by another team member.
  - The reviewer must verify compliance with the **Definition of Done** and **task acceptance criteria**.

#### Conception
- Export an **image preview** of the class diagram at the end of the sprint (not after each modification).
- Ensure the class diagram is **tracked with the code** in the main repository.
---

## When ending a sprint
### End-of-Sprint Reports
- Create **end-of-sprint reports** as GitHub issues:
  - Provide a **succinct, readable summary** of the sprint.
  - Include:
    - **Sprint Objective Summary**: Description of the sprint goal and where the produced content was merged (e.g., commit ID on `develop`).
    - **Stories Accomplished**: List of completed stories, with **links to relevant wiki pages** and **code parts** (e.g., pull requests or specific commits).
    - **Unfinished Work**: What remains to be done.
    - **Breaking Changes**: Any framework changes or API incompatibilities.
    - **Link to the Definition of Done**: To clarify what it means for a task to be finished.
  - Keep the issue **open** for future reference.
  - Optionally, include a list of tasks (fixes or ideas) for the next sprint.
  - Ensure the report is **correctly formatted** and **understandable**.

### Documentation
- Ensure that the **README** and **wiki** are up to date and accurate:
  - **README**:
    - Include **quick setup instructions** with precise dependency versions and installation guides.
    - Provide commands to **run all tests** and **run a specific test**.
    - Describe the **folder structure** with the right level of detail (e.g., business folders but not common files like `.gitignore`).
    - Mention the **entry point** of the application.
    - Include **environment-specific commands** for creating deliverables (e.g., dev, prod).
    - Mention **test coverage**.
  - **Wiki**:
    - Document **technology choices** with figures, statistics, and links to official sources.
    - Avoid including **usage example code** in the wiki; link to test classes instead.
    - Diagrams (e.g., class diagrams) should exist only in the main repository and be tracked with the code.
  - Avoid references that may change (e.g., repository URLs or copyright years).
  - Cross-check updated documentation with another team member to ensure completeness and accuracy.