This **Product 1** has been generated from the derivation of [todo-app](https://github.com/vlondonoo/todo-app) using [spl-engine](https://github.com/AlexCortinas/spl-js-engine/wiki/Documentaci%C3%B3n) or [VariaMos tool](https://github.com/VariaMosORG/VariaMos/wiki), which is the base for the next products. The output result is in the [output-todo-base](https://github.com/vlondonoo/todo-app-output-docker/tree/output-todo-base) branch.

**Product 1** has a MySQL database, a local image storage system, and Debian  OS. The figure below shows its configuration.



![Deployment structure-Page-2 drawio (7)](https://user-images.githubusercontent.com/31322102/156936288-b550dd78-cf20-4d16-ab2b-4b85f7a3192d.png)






## Settings to add deployment components.

In order to dockerize this **Product 1** in comparison with the **[output-based application](https://github.com/vlondonoo/todo-app-output-docker/tree/output-todo-base)**, some configuration files are added to deploy it.

### 1.  **[Dockerfile](https://dockerlabs.collabnix.com/beginners/dockerfile/Writing-dockerfile.html)**:
It is a simple text file that contains the commands a user could call to assemble an image.
This file is found at the [_todo-app-output-docker/Dockerfile_](https://github.com/vlondonoo/todo-app-output-docker/blob/main/Dockerfile) repository, and below is the file content:

  ![image](https://user-images.githubusercontent.com/31322102/154849395-abb09440-4ba7-4eed-8022-ba51d9c07722.png)

   For the nodejs application was configured a Dockerfile with a node image based on Debian OS(this case node:stretch image), the images can be selected or downloaded in the [Docker hub](https://hub.docker.com/_/node).

   WORKDIR will be the path of the project where docker is being executed.

   RUN instruction is to install the packages needed to run the project.

   COPY instruction is to copy all the files that are found in the project.

   EXPOSE is the port that will be used to run the application.

   CMD is the command needed to run the project.

### 2. **Docker-compose.yml**:
It is a tool for defining and running multi-container Docker applications.
This file is found at the [_todo-app-output-docker/docker-compose.yml_](https://github.com/vlondonoo/todo-app-output-docker/blob/main/docker-compose.yml) repository. Below is the file content

![image](https://user-images.githubusercontent.com/31322102/154849456-e64d644e-d9b3-4e4b-9b6d-2555c3c5dedd.png)

For the database is configured an image _mysql:5.7_, that can be found in [docker hub](https://hub.docker.com/search?q=mysql&type=image).
The environment parameters described are the _MySQL credentials_ as username and password, also there are configured the _exposed ports_ where the application will be running.

### 3.  **.env**:
This file has the configuration needed for the project as MySQL information as private credentials. It is found at the [todo-app-output-docker/.env.docker.example](https://github.com/vlondonoo/todo-app-output-docker/blob/main/.env.docker.example) repository. Below is the file containing the main branch in this todo-app-output-docker repository

  ![image](https://user-images.githubusercontent.com/31322102/155894679-d0fbee4e-6fd5-408d-be9d-96556fdb12ed.png)

 As **Product 1**  is using the [sequelize ORM](https://sequelize.org/) therefore, it is important to specify the dialect parameter, which specifies the database to work with.
This case the dialect is MySQL and the host depends on where is running the project,as a dockerized project should be the name of configuration name for the database in the docker-compose.yml.

![image](https://user-images.githubusercontent.com/31322102/156937654-828ff6e3-e933-4e94-a6b6-9c7c2f356759.png)


## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [main branch](https://github.com/vlondonoo/todo-app-output-docker).
1. Configure the [.env file](https://github.com/vlondonoo/todo-app-output-docker/blob/main/.env.docker.example) which is at the root of the project, setting the _username_ and _password_ MySQL credentials.
1. In the Terminal go to project path and run the command `docker-compose up`.
1. Go to `localhost:3000` or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)




