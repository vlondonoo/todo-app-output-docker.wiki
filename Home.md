todo-app-output-docker is a project which has three different generated products from the [todo-app](https://github.com/vlondonoo/todo-app) project, which were  dockerized by three different variabilities:

 1. Database: they were MySQL and Postgres.
 2. Operative System: it was selected between  Debian and Ubuntu.
 3. Storage: it was selected between the local environment and Google Cloud Platform.


As a result of the variabilities above, the products generated are:

 * **Product 1:** MySQL database, local storage, and Debian node image.
 * **Product 2:** Postgres database, local storage, and Debian node image.
 * **Product 3:** MySQL database, Google Cloud Platform for storage, and Debian node image.
 * **Product 4:** MySQL database, local storage, and Ubuntu node image.

The diagram below describes how were obtained the four products. 
**Product 1** was taken as a base to do the other configurations and thus generate the other products. Additionally, the next pages detail the configuration of each of the products.




![Deployment structure-Page-3 drawio (7)](https://user-images.githubusercontent.com/31322102/156942360-e8db0b3f-b464-4164-bc6e-0261c69d3381.png)







