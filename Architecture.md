### Architecture type

The application is designed as a single-page application with client-side rendering and follows a monolithic architectural style. 

The design focuses on modularization by using a component-based framework and dividing the system into distinct components, each dedicated to a single functionality.

All database interaction will be through a REST API that runs on the server side and uses JSON-formatted responses. This will make it easier to scale to a mobile application (a non-functional requirement mentioned in the application description) since mobile applications often use RESTful web services to communicate with the server.

### Design pattern

The Model-View-Presenter (MVP) pattern will be implemented to ensure components are well-separated, with a focus on high cohesion and low coupling.

For layer communication within [Sveltekit](https://kit.svelte.dev):

- [Component props](https://learn.svelte.dev/tutorial/declaring-props) will be used to pass data and state between components, with the inclusion of Data Transfer Objects (DTOs) to simplify data handling and minimize the use of primitive data types.
- [Component events](https://svelte.dev/docs/component-directives) will be used to enable interactions between components.
