This is `eve-nexus`, an app for EVE Online that will help players organize all their in-game activities, including characters, industry, trading, planetary industry, and more. We will open source it to allow the community to contribute.

The architecture is:

- eve-esi-python: A python client for interacting with EVE Online's ESI (EVE Swagger Interface). It is generated using `openapi-generator` with ESI's OpenAPI 3 specs. You can check the generation script in the `eve-esi-python/scripts` directory. The client library is designed to be used by the backend and other components of the application.
- eve-nexus-frontend: React frontend
- eve-nexus-backend: Python FastAPI backend that uses `eve-esi-python` to interact with EVE Online's ESI and provides a REST API. Will contain many different things such as authentication, caching, and more. This is a production-grade backend that needs to be able to serve at least 10,000 concurrent users.
- eve-nexus-database: PostgreSQL database for storing user data, character data, and other persistent information.

We be will working on the many facets of this app in the following order:

- eve-esi-python
- eve-nexus-backend
- eve-nexus-database
- eve-nexus-frontend

This means that the client library itself is the most important part of the project, then the backend as it will have to handle many concurrent users, then the database, and finally the frontend which will be the least important part of the project.

The project is structured to allow for easy development and contribution. Each component has its own repository, and we will provide documentation for each part to help contributors get started.
We will also provide a development environment that allows contributors to run the entire stack locally, including the frontend, backend, and database. This will make it easy for contributors to test their changes and see how they affect the overall application.
We will also provide a CI/CD pipeline that will run tests and build the application for deployment. This will ensure that the application is always in a deployable state and that changes can be made safely.

We have already generated the `eve-esi-python` client library and published it to PyPI. But since it only contains generated code, we still need to create our core features. To this end we have added the `eve-esi-python/core` directory, along with adding it to the .openapi-generator-ignore file so that it is not overwritten by the generator should we need to regenerate any code.
