This **Product 1** has been generated from the derivation of [todo-app](https://github.com/vlondonoo/todo-app) using [spl-engine](https://github.com/AlexCortinas/spl-js-engine/wiki/Documentaci%C3%B3n) or [VariaMos tool](https://github.com/VariaMosORG/VariaMos/wiki), which is the base for the next products. the output result is in [output-todo-base](https://github.com/vlondonoo/todo-app-output-docker/tree/output-todo-base) branch.

**Product 1**, has MySQL database, a local image storage system, and Debian  OS. The figure below shows its configuration.



![Deployment structure-Page-2 drawio (7)](https://user-images.githubusercontent.com/31322102/156936288-b550dd78-cf20-4d16-ab2b-4b85f7a3192d.png)






## Settings to add deployment components.

In order to dockerize this **Product 1** in comparison with the **[output-based application](https://github.com/vlondonoo/todo-app-output-docker/tree/output-todo-base)**, some configuration files are added to deploy it.

### 1.  **[Dockerfile](https://dockerlabs.collabnix.com/beginners/dockerfile/Writing-dockerfile.html)**:
It is a simple text file that contains the commands a user could call to assemble an image.
This file is found at [_todo-app-output-docker/Dockerfile_](https://github.com/vlondonoo/todo-app-output-docker/blob/main/Dockerfile) repository, bellow is the file content:

  ![image](https://user-images.githubusercontent.com/31322102/154849395-abb09440-4ba7-4eed-8022-ba51d9c07722.png)

   Since this is a node js app, it is configured the node image in the Dockerfile, for this case it is the node:stretch image which is a Debian OS, the 
   image can be selected or downloaded in the [Docker hub](https://hub.docker.com/_/node).

   WORKDIR is going to be the path of the project where docker is being executed.

   RUN instruction is to install the packages needed to run the project.

   COPY instruction is to copy all the files that are found in the project.

   EXPOSE is the port that is going to be used to run the application.

   CMD is the command needed to run the project.

### 2. **Docker-compose.yml**:
It is a tool for defining and running multi-container Docker applications.
This file is found at [_todo-app-output-docker/docker-compose.yml_](https://github.com/vlondonoo/todo-app-output-docker/blob/main/docker-compose.yml) repository. Bellow is the file content

![image](https://user-images.githubusercontent.com/31322102/154849456-e64d644e-d9b3-4e4b-9b6d-2555c3c5dedd.png)

For the database is configurated an image _mysql:5.7_, that can be found in [docker hub](https://hub.docker.com/search?q=mysql&type=image),
the environment commands are the _MySQL credentials_, also are configured there the _exposed ports_.

### 3.  **.env**:
It is a file that has the configuration needed that is set for the project as MySQL information. This file is found at [todo-app-output-docker/.env.docker.example](https://github.com/vlondonoo/todo-app-output-docker/blob/main/.env.docker.example) repository, bellow is the file containing the main branch in this todo-app-output-docker repository

  ![image](https://user-images.githubusercontent.com/31322102/155894679-d0fbee4e-6fd5-408d-be9d-96556fdb12ed.png)

 As **Product 1**  is using the ORM [sequelize ](https://sequelize.org/) is important to specify the dialect which means the database, for this case is MySQL and the host which depends on where is running the project, here as a dockerized project should be the name of configuration name for the database in the docker-compose.yml.

![image](https://user-images.githubusercontent.com/31322102/156937654-828ff6e3-e933-4e94-a6b6-9c7c2f356759.png)


## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [main branch](https://github.com/vlondonoo/todo-app-output-docker).
1. Configure the [.env file](https://github.com/vlondonoo/todo-app-output-docker/blob/main/.env.docker.example) which is at the root of the project, setting the _username_ and _password_ MySQL credentials.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to `localhost:3000` or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)




