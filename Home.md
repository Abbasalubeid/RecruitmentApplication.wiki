This page consists of documented decisions taken before the development of this project. The focus here is on aspects not included in the [application-description](https://github.com/Abbasalubeid/RecruitmentApplication/files/14169581/application-description.pdf) and [tasks-affecting-grade](https://github.com/Abbasalubeid/RecruitmentApplication/files/14169584/tasks-affecting-grade.pdf). Therefore, decisions about which browsers to support and predefined approaches to authentication and authorization will not be discussed here.

## Table of Contents
- [Tools](#tools)
- [Architecture Type and Design Pattern](#architecture-type-and-design-pattern)
- [Coding Standards](#coding-standards)

## Tools

### Task management

[Trello](https://trello.com)

### Build tool

[npm](https://www.npmjs.com)

### Version Control

The group members use Git and GitHub for version control and code collaboration. 

#### Workflow:

- Members pull the latest changes from the main branch to ensure their local copy is up-to-date.
- For new features, a branch is created with the format `feature/descriptiveName`.
- After completing work on a feature, the branch is pushed to GitHub. A pull request is then made, requiring a review by at least one other team member before merging into the main branch.

### Deployment

[Google Cloud](https://cloud.google.com)

### IDE

[Visual Studio Code](https://code.visualstudio.com)

## Languages

- [Typescript](https://www.typescriptlang.org)
- [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)

## Database

- [PostgreSQL](https://www.postgresql.org) with [Prisma](https://www.prisma.io) as the Object Relational Mapping (ORM) tool.

## Frameworks and libraries

- [SvelteKit](https://kit.svelte.dev) 

- [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)

- [cookie](https://www.npmjs.com/package/cookie)

- [bcrypt](https://www.npmjs.com/package/bcrypt)

- [Tailwind CSS](https://tailwindcss.com)

- [Skeleton UI](https://www.skeleton.dev)

## Architecture Type and Design Pattern

### Architecture type

The application is designed as a single-page application with client-side rendering and follows a monolithic architectural style. 

The design focuses on modularization by using a component-based framework and dividing the system into distinct components, each dedicated to a single functionality.

All database interaction will be through a REST API that runs on the server side and uses JSON-formatted responses. This will make it easier to scale to a mobile application (a non-functional requirement mentioned in the application description) since mobile applications often use RESTful web services to communicate with the server.

### Design pattern

The Model-View-Presenter (MVP) pattern will be implemented to ensure components are well-separated, with a focus on high cohesion and low coupling.

For layer communication within [Sveltekit](https://kit.svelte.dev):

- [Component props](https://learn.svelte.dev/tutorial/declaring-props) will be used to pass data and state between components, with the inclusion of model objects to simplify data handling and minimize the use of primitive data types.
- [Component events](https://svelte.dev/docs/component-directives) will be used to enable interactions between components.


## Coding Standards

### Conventions

- The group members will use Prettier as a code formatter and Eslint as a static analyser.
- camelCase for function and variable naming.
- PascalCase for class naming.
- A function will not do more than one thing.
- All functions will be commented.
- Parts of code that are hard to understand intuitively will be commented.

### Composite views

One page will consist of different reusable UI components stacked over each other. This is to avoid duplicated code which is common for views that share common elements.

### Validation

- All data entered by a user will be validated.
- Validation code will be defined once and reused throughout the application.
- The view layer will manage basic validations to ensure that data types and formats are correct, such as numeric values and email formats.
- The model layer will be responsible for validations involving business logic or database interactions, such as verifying user credentials.
- Client-side validation will be implemented to eliminate unnecessary requests to the server.
- Server-side validation will also be implemented since the client is not trustworthy.

### Error Handling

- Global and reusable error handlers.
- The UI will not show system errors, instead, it will display user-friendly messages for front-end errors.
- Errors will be thrown with correct status codes and clear messages.
- Errors will be logged for backend analysis.

