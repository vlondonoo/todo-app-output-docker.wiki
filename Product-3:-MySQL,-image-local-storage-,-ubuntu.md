This **Product 3** is based on [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian) with the next configuration.


![Deployment structure-Page-2 drawio (8)](https://user-images.githubusercontent.com/31322102/156936340-fc174d7d-0355-4aee-a771-035b73def3cb.png)




## Changes from product 1
  To dockerize this **Product 3** using Ubuntu OS, local storage, and MySQL database. The only change is at [todo-app-output-docker/Dockerfile](https://github.com/vlondonoo/todo-app-output-docker/blob/node-12-image/Dockerfile) which is found in the  node-12-image branch in this todo-app-output-docker repository, bellow is the file content and the lines with a red box are the specific changes to the file in comparison with **Product 1**.

![image](https://user-images.githubusercontent.com/31322102/154850952-e8bae51f-a041-4cb4-b9cd-2d101c5e8580.png)

This change is about the image version, for this is _node:12_ image which is ubuntu OS.

## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [node-12-image](https://github.com/vlondonoo/todo-app-output-docker/tree/node-12-image) branch.
1. Configure the .env file which is at [todo-app-output-docker/.env.docker.example](https://github.com/vlondonoo/todo-app-output-docker/blob/node-12-image/.env.docker.example), setting the _username_ and _password_ MySQL credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to `localhost:3000` or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)





