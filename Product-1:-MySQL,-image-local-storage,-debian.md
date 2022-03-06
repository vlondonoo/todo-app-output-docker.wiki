This **Product 1** has been generated from the derivation of [todo-app](https://github.com/vlondonoo/todo-app) using [spl-engine](https://github.com/AlexCortinas/spl-js-engine/wiki/Documentaci%C3%B3n) or [VariaMos tool](https://github.com/VariaMosORG/VariaMos/wiki), which is the base for the next products. the output result is in [output-todo-base](https://github.com/vlondonoo/todo-app-output-docker/tree/output-todo-base) branch.

For this **Product 1**, MySQL database is being configured, additionally it has local image storage system, and Debian  OS.



![Deployment structure-Page-2 drawio (7)](https://user-images.githubusercontent.com/31322102/156936288-b550dd78-cf20-4d16-ab2b-4b85f7a3192d.png)






## Settings to add deployment components.

In order to dockerize this first product in comparison with the output-based application, some configuration files are added to deploy it.

### 1.  **[Dockerfile](https://dockerlabs.collabnix.com/beginners/dockerfile/Writing-dockerfile.html)**:
It is a simple text file that contains the commands a user could call to assemble an image.
This file is found at _todo-app-output-docker/Dockerfile_ repository ([go to this link](https://github.com/vlondonoo/todo-app-output-docker/blob/main/Dockerfile)), here is the file content:

  ![image](https://user-images.githubusercontent.com/31322102/154849395-abb09440-4ba7-4eed-8022-ba51d9c07722.png)

   Since this is a node js app, it is configured the node image in the Dockerfile, for this case it is the node:stretch image which is a Debian OS, the 
   image can be selected or downloaded in the [Docker hub](https://hub.docker.com/_/node).

   WORKDIR is going to be the path of the project where docker is being executed.

   RUN instruction is to install the packages needed to run the project.

   COPY instruction is to copy all the files that are found in the project.

   EXPOSE is the port that is going to be used to run the application.

   CMD is the command needed to run the project.

### 2. **Docker-compose.yml**:
It is a tool for defining and running multi-container Docker applications
this file is found in the project root of the main branch in this todo-app-output-docker repository, here is the file content:

![image](https://user-images.githubusercontent.com/31322102/154849456-e64d644e-d9b3-4e4b-9b6d-2555c3c5dedd.png)

for the database is configurated an image mysql:5.7 that can be found in [docker hub](https://hub.docker.com/search?q=mysql&type=image)
the environment commands are the MySQL credentials, also are configured there the exposed ports.

### 3.  **.env**:
It is a file that has the configuration needed that is set for the project as MySQL information. This file is found in the project root of the main branch in this todo-app-output-docker repository, here is the file content:

  ![image](https://user-images.githubusercontent.com/31322102/155894679-d0fbee4e-6fd5-408d-be9d-96556fdb12ed.png)

 as for the project is using the ORM [sequelize ](https://sequelize.org/) is important to specify the dialect which means the database that for this case is MySQL and the host which depends on where is running the project, here as a dockerized project should be the name of configuration name for the database in the docker-compose.yml.

## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [main branch](https://github.com/vlondonoo/todo-app-output-docker).
1. Configure the .env file which is at the root of the project, setting the user and password MySQL credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to _localhost:3000_ or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)




