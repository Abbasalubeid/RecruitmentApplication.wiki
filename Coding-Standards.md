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
