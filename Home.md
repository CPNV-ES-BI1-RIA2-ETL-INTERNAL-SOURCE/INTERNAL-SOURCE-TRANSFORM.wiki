# INTERNAL-SOURCE-TRANSFORM Wiki

Welcome to the **INTERNAL-SOURCE-TRANSFORM** Wiki! This technical documentation is designed to support contributors and users in understanding, developing, and maintaining this .NET 8-based microservice. Below, you will find an overview of the project, its architecture, and links to key resources.

## Overview

**INTERNAL-SOURCE-TRANSFORM** is part of a larger ETL software ecosystem and fulfills the **transformation** function for data ingested from internal sources. The solution is designed with modularity in mind, comprising a RESTful API, data parsers, business transformation logic, and shared interfaces to ensure seamless integration and extensibility.

This part of the project is built using **.NET 8** and adheres to industry-standard coding conventions and workflows. With thorough documentation, testing strategies, and a clearly defined architecture.

You can find more details about the global vision of this project [here](https://cpnv-es-ngy.gitbook.io/bi1-backlog/projet/vision).
## Key Topics

### Getting Started
To begin using or contributing to the project, visit the [README.md](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-TRANSFORM#internal-source-transform) file in the repository for setup instructions, build commands, and guidelines for running the application locally or via Docker.

### Architecture Overview
The solution consists of the following key components:
- **[Document Parser](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-TRANSFORM/wiki/DocumentParser/)**: Converts  raw file line by line (as a json array of strings) into structured formats.
- **[Business Transformer](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-TRANSFORM/wiki/BusinessTransformer)**: Processes parsed data to drive business insights.
- **RESTful API**: Exposes endpoints for consuming the transformed data.

Refer to the [UML Diagrams](../Doc/UML.asta) for visual representations of the architecture and dependencies.

### Contributing
The project follows the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) and uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Please adhere to these practices when contributing. Pull requests should target the `develop` branch.

- For detailed contribution guidelines, see the [Definition of Done](https://cpnv-es-ngy.gitbook.io/bi1-backlog/projet/definition-of-done).
- For informations about the implementation process, see the [roadmap](https://cpnv-es-ngy.gitbook.io/bi1-backlog/projet/roadmap).

