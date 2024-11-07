## Testing Framework: JEST

We use the **JEST** framework as our primary testing tool for both the front-end and back-end components of our application.

- **Front-end**: JEST is used to run unit and integration tests, ensuring that individual components render and behave as expected in response to user interactions.
- **Back-end**: JEST verifies that API endpoints function correctly and that business logic processes data accurately.

### Stubs and Mocks

Stubs and mocks will enable us to replace real dependencies such as database accesses. This will allow us to test individual components quickly and effectively increasing the modularity of our testing. We will no longer require real access to a live database. 

## CI Pipeline

We implemented our continuous integration pipeline using **Github Actions** which allows us to automate any workflow within our repository. We simply create a folder named .github and under the sub-folder workflows, we place YAML files with the various system tests or unit tests we wish to run. Finally, we specify the requirements of our testing system (base image, dependencies, etc.) and include a trigger (on pushes to main branch) and voilà, everything is now automated. Below is a simple sketch of the flow for our CI pipeline.

<img width="1639" alt="CI-pipeline-01" src="https://github.com/user-attachments/assets/6a640910-4deb-42e9-96fc-e47a9d7f6dc3">

