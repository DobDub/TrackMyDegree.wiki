## Containerization tool: 
- ### Docker / Docker-compose:
  - Docker: Docker will be used to containerize each component of the application—frontend, backend, and database. Each service will have its own Docker container, allowing isolated and manageable environments for each component.
  - Docker Compose: Docker Compose will be used to manage and run multi-container Docker applications. By defining each service in a docker-compose.yml file, we can start, stop, and orchestrate the entire application with a single command.

## Frontend: 
- ### Libraries:
  - **ReactJS:** React is a JavaScript library for creating user interfaces. React is easy to integrate with other JavaScript libraries and frameworks. It is also a very versatile choice for cross-platform development.

## Backend:
- ### Framework:
  - **ExpressJS:** Express is a lightweight and adaptable web application framework for Node.js. We pair Express with **Typescript** to build a robust API, which can be easily accessed from the frontend to communicate with our database.
- ### Libraries:
  - **mysql:** Node.js driver for MySQL database. Allows fast interfacing between our MYSQL database and ExpressJS backend.

## Database:
  - **MySQL:** Fast, secure, and reliable relational database. 