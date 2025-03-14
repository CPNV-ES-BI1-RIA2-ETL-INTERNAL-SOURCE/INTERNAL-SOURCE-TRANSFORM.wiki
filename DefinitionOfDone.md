# Definition of Done
## Global
- You need to respect the [Global Definition of Done](https://cpnv-es-ngy.gitbook.io/bi1-backlog/projet/definition-of-done)
## Branching workflow
- Branches follow the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
- Before any code is merged in develop, it must be reviewed and approved by an other person. 
  - This other person also guarantees compliance with the definition of done + task acceptance criteria.
  - Delete old features (local and distant) after merge
- Branch and commit strategies are strictly applied
  - Make sure that the prefix verb (when using conventional commits) used at the time of commit is the correct one.
  - The name of a feature is in snake_case : `feature/<feature_branch>`.
  - A feature branch corresponds to a task or story. In the event of a refactor or fixes related to this feature, it can be reopened (don't make a refactor/feature_name branch).
- A global refactor impacting the whole project can be done directly on develop branch.
## Development practices
- Code respect [Microsoft C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions).
- Any class that is used by another must provide an interface, to facilitate the principles of dependency injection and mocking (except for structures with no logic and simple utilities).
- Log crucial information (like exceptions) with a logger.
  - Exceptions rethrown must not lost the initial stack trace and message.
### Tests
- Default to behavior-driven development / test behavior rather than code. In the rare case where a unit test does not follow BDD principles, this choice must be justified.
- Use Assetions on Setup so the test can fail early and not for the wrong reason.
## Conception
- Class diagrams are up to date.
- A image preview is exported at the enf of sprint (not after each modification).
- The class diagram is in the main repository and tracked with the code.
- External dependencies (at least, important ones) are mentioned in the class diagram.
- Class diagram must not be coupled with a specific coding language (things like naming, array, etc. use the UML standard and not the language standard).
## End-of-sprint reports
- They take shape as issues on GitHub
- There are a succinct, readable summary of what happened
- They must contain :
  - Sprint Objective Summary (description + where the content produces was merged, eg. commit id on develop)
  - What has been done / stories accomplished (possibly by whom)
    - With **links to wiki** (for example, to justify new choices taken)
    - With **links to code parts** (or pull request / particular commit) where mentioning a component / system
  - What hasn't been done / what remains to be done
  - Link to the Definition of Done (To show what it means to say a task is finished)
  - What are the breaking changes (framework change or breaking old API compatibility for end user, etc.)
- Issue should remain open
- Correct syntax and understandable
- You *can* already add a list of tasks (fixes or ideas) for the next sprint
- Don't explain troubleshooting that occured during the sprint, a link to wiki is sufficient (or installation guide if needed).
## Readme / Documentation
- Must not contain references that may change (such as the URL of the repository or a copyright with the year)
- The expected results must be present for all commands to execute
- Don't mention / engage CPNV in documentation
- If you quote a source, please include the link
- Cross check update documentation with an other person to reduce potential problems / missing info required in the definition of done
### Readme specific (quick setup content)
- Dependencies versions are up to date
  - with precise version and installation guide
  - maybe a command to check if the version installed is the one expected
- In the readme, two commands must be present to run the tests (one to run all the tests and one to run a specific test).
- The folder structure in readme have the right amount of description.
  - add description for business folders but not for common things like .gitignore or docs
  - mention the entrypoint
- Readme have licence mentioned with a link to it
- Different commands to create a flavored deliverable for environment like dev or prod (because dependencies will not be the same, build is optimized or debuggable, etc.) 
  - .env should have one version per environment
- Mention test coverage in the readme
### Wiki (how to + why content)
- Don't include usage example code in wiki, link to a test class instead
- Diagrams linked and specific to a given moment in development (such as class diagrams) must not appear in the wiki. These should exist only in the main repository and tracked with the code.
  - Note: you can include an overview that is unlikely to change
- Technology choices are documented in the wiki (not in the reamde).
  - Figures and statistics are provided
  - Official sources are linked