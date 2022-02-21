This is MySQL database custom configuration for todo app derivated project

This configuration is to dockerize the project using a **local environment**, a **Debian OS**, and **MySQL database**, the version of this variability is in the  **main** branch of this project

Since this is a node js app, it is configured the node image in the Dockerfile, for this case it is the node:stretch image, also the image can be selected or downloaded in the [Docker hub](https://hub.docker.com/_/node)

![image](https://user-images.githubusercontent.com/31322102/154849395-abb09440-4ba7-4eed-8022-ba51d9c07722.png)


Apart from that in the docker-compose up is configurated an image mysql:5.7 and all needed to connect with a MySQL database,
the configuration used for this case can be seen in the following image

![image](https://user-images.githubusercontent.com/31322102/154849456-e64d644e-d9b3-4e4b-9b6d-2555c3c5dedd.png)


Finally, the environment variables are defined to be customized related to the database

![image](https://user-images.githubusercontent.com/31322102/154849550-2076c65f-2a2b-450f-ad20-4e7c1e618974.png)

