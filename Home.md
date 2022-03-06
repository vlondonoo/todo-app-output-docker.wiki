todo-app-output-docker is a project which has three different generated products from [todo-app](https://github.com/vlondonoo/todo-app) project which were  dockerized by three different variabilities:

 1. Database: they were MySQL and Postgress.
 2. Operative System: it was selected between  Debian and ubuntu.
 3. Storage: it was selected between local environment and google cloud platform.


As a result of the variabilities above the products generated are:

 1. MySQL database, local storage, and Debian node image.
 1. Postgres database, local storage, and Debian node image.
 1. MySQL database, google cloud platform for storage, and Debian node image.
 1. MySQL database, local storage, and ubuntu node image.

The diagram below describes how were obtained the four products. 
**Product 1** (First item mentioned above) was taken as a base in order to do the other configurations and thus generate the other products. Additionally, the next pages detail the configuration of each of the products.




![Deployment structure-Page-3 drawio (7)](https://user-images.githubusercontent.com/31322102/156942360-e8db0b3f-b464-4164-bc6e-0261c69d3381.png)







