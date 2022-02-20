This is MySQL database custom configuration for todo app derivated project

This is configuration to dockerize the project using a **local environment**, a **Debian OS**, and **MySQL database**, the version of this variability is in the  **main** branch of this project

Since this is a node js app, it is configured the node image in the Dockerfile, for this case it is the node:stretch image, also the image can be selected or downloaded in the [Docker hub](https://hub.docker.com/_/node)

![image](https://user-images.githubusercontent.com/31322102/154848498-3a49ef15-dd9a-4f10-ae9a-2a41b282c2cb.png)


Apart from that in the docker-compose up is configurated an image mysql:5.7 and all needed to connect with a MySQL database,
the configuration used for this case can be seen in the following image

![image](https://user-images.githubusercontent.com/31322102/152727127-873c0d74-a331-4f94-9524-1e246466e318.png)


Finally, the environment variables are defined to be customized related to the database

![image](https://user-images.githubusercontent.com/31322102/152727345-6d33d283-fe5c-4622-aa11-4a61dc45ccb5.png)
