## Rollout Strategy

In order to deploy our application we wanted a versatile and intuitive platform that would easy to use. We are currently researching various options such as Digital Ocean, Heroku, Exoframe and Vercel. We are leaning towards the Vercel platform as it would be free to host our application. We plan on automatically deploying to Vercel with the use of a github actions workflow that will trigger a deployment every time we push to the main branch.

### Issues with Hosting Platforms
- Some issues were raised during research such as would we be able to deploy our back-end on Vercel? We found that some users were successful in hosting their back-end on Vercel but in some cases it was simpler to deploy using Heroku (this could also be a possibility for our application).
- Vercel also does not offer direct docker image deployments which could be an issue as we are using docker to containerize our application. More information @ [Vercel Docker](https://vercel.com/guides/does-vercel-support-docker-deployments). A good alternative is [Exoframe](https://exoframejs.github.io/exoframe/) which offers hosting services for docker based applications. 


## Testing Framework: JEST

We use the **JEST** framework as our primary testing tool for both the front-end and back-end components of our application.

- **Front-end**: JEST is used to run unit and integration tests, ensuring that individual components render and behave as expected in response to user interactions.
- **Back-end**: JEST verifies that API endpoints function correctly and that business logic processes data accurately.

### Stubs and Mocks

Stubs and mocks will enable us to replace real dependencies such as database accesses. This will allow us to test individual components quickly and effectively increasing the modularity of our testing. We will no longer require real access to a live database. 

## CI Pipeline

We implemented our continuous integration pipeline using **Github Actions** which allows us to automate any workflow within our repository. We simply create a folder named .github and under the sub-folder workflows, we place YAML files with the various system tests or unit tests we wish to run. Finally, we specify the requirements of our testing system (base image, dependencies, etc.) and include a trigger (on pushes to main branch) and voilà, everything is now automated. Below is a simple sketch of the flow for our CI pipeline.

<img width="1639" alt="CI-pipeline-01" src="https://github.com/user-attachments/assets/6a640910-4deb-42e9-96fc-e47a9d7f6dc3">

