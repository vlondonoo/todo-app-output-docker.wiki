Intro

este es un segunto producto que esta basado en el producto 1 --- lo que cambia es postgres


## Cambios vs prodcto 1

2.1 Cambios en el archivo env
imagen y explicacion de cada file, como por ejemplo el dialec



## Execution  -- cpuy paste, especificar ptyh especifico de cd uno de los archivos vambiados




This is a derivate product of [todo app](https://github.com/vlondonoo/todo-app) project and it is based on [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian) with MySQL configuration.

To configure the Postgres database instead of MySQL it was needed to do some changes in the env environment because it is being used sequalize ORM. For the DIALECT variable was needed to change for Postgres also the credentials, for the docker-compose was changed the DB image and the volume path this configuration is the [postgres-image](https://github.com/vlondonoo/todo-app-output-docker/tree/postgres-image) branch

The following images are the new configurations:
**.env file**

![image](https://user-images.githubusercontent.com/31322102/154850725-5be92999-2149-40fa-aac9-0ba467827514.png)




**docker-compose file**

![image](https://user-images.githubusercontent.com/31322102/154850483-f0253934-68af-418b-983c-1d124002b07d.png)
