This **Product 2** is based on MySQL [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian) with the configuration bellow.




![Deployment structure-Page-2 drawio (6)](https://user-images.githubusercontent.com/31322102/156936231-f9f532a1-35c8-4dc1-843a-8962aea9bb9f.png)



## Changes from product 1
  To dockerize this **Product 2** using database variability, with local storage and Debian OS. these changes are in [postgres-image](https://github.com/vlondonoo/todo-app-output-docker/tree/postgres-image) branch.

  The next files changes are needed and the lines with a red box are the specific changes to the files in comparison with **Product 1**.

  ### 1. **docker-compose**

 This file is found at [_todo-app-output-docker/docker-compose.yml_](https://github.com/vlondonoo/todo-app-output-docker/blob/postgres-image/docker-compose.yml) of the postgres-image branch in this todo-app-output-docker repository.

   ![image](https://user-images.githubusercontent.com/31322102/154850483-f0253934-68af-418b-983c-1d124002b07d.png)

   For this case instead, use a MySQL image is set a Postgres image with _14.1alpine_ version also is set a different path for the volume, this time pointing to a _PostgreSQL_.


  ### 2. **.env** 

 This file is found at [todo-app-output-docker/.env.docker.example](https://github.com/vlondonoo/todo-app-output-docker/blob/postgres-image/.env.docker.example) repository, bellow is the file containing from postgres-image branch in this todo-app-output-docker repository.


  ![image](https://user-images.githubusercontent.com/31322102/154850725-5be92999-2149-40fa-aac9-0ba467827514.png)

   It is important to change the dialect where is set the type of database is used, this configuration is needed in that way because it is using sequelize ORM.


## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [postgres-image](https://github.com/vlondonoo/todo-app-output-docker/tree/postgres-image) branch.
1. Configure the .env file which is at [todo-app-output-docker/.env.docker.example](https://github.com/vlondonoo/todo-app-output-docker/blob/postgres-image/.env.docker.example), setting the _username_ and _password_ Postgres credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to `localhost:3000` or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)




