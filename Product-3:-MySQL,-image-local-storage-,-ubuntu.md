This is the third product configured based on [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian) which is derivated from [todo app](https://github.com/vlondonoo/todo-app) project.


![Deployment structure-Page-2 drawio (8)](https://user-images.githubusercontent.com/31322102/156936340-fc174d7d-0355-4aee-a771-035b73def3cb.png)




## Changes from product 1
  To dockerize this new application using image variability which this time is Ubuntu OS, using local storage and MySQL database. The change needed is in [node-12-image](https://github.com/vlondonoo/todo-app-output-docker/tree/node-12-image) branch.

  The only change is in the Dockerfile which is found in the project root of the node-12-image branch in this todo-app-output-docker repository, here is the file content:

![image](https://user-images.githubusercontent.com/31322102/154850952-e8bae51f-a041-4cb4-b9cd-2d101c5e8580.png)

This change is about the image version this time is selected node:12 which is ubuntu OS.

## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [node-12-image](https://github.com/vlondonoo/todo-app-output-docker/tree/node-12-image) branch.
1. Configure the .env file which is at the root of the project, setting the user and password MySQL credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to _localhost:3000_ or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)





