## 📂 Directory structure

Originzero is split up in different modules which are all in a single mono repository.

The most important directories:

- [/packages](/packages) - All originzero modules
- [/packages/editor](/packages/editor) - React frontend components
- [/packages/api-gateway](/packages/api-gateway) - Central api gateway to access all APIs safely and efficiently
- [/packages/entity-api](/packages/entity-api) - All entities like workspaces, projects, flows, users, etc.
- [/packages/flow-runtime](/packages/flow-runtime) - Runtime algorithm that handles flow execution, concurrency, and parallelism, and also includes nodes.
  - **Contact us before starting on any changes here**
- [/packages/dockerize-api](/packages/dockerize-api) - A package that creates a container for each flow created
- [/packages/math-service](/packages/math-service) - Allows the Calculate node to handles complex mathematical operations