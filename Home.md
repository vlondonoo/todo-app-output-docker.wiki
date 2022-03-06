todo-app-output-docker is a project which has three different generated products from [todo-app](https://github.com/vlondonoo/todo-app) project which were  dockerized by three different variabilities:

 1. Database: they were MySQL and Postgress.
 2. Operative System: it was selected between  Debian and ubuntu.
 3. Storage: it was selected between local environment and google cloud platform.


As a result of the variabilities above the products generated are:

 1. MySQL database, local storage, and Debian node image.
 1. Postgres database, local storage, and Debian node image.
 1. MySQL database, google cloud platform for storage, and Debian node image.
 1. MySQL database, local storage, and ubuntu node image.

The first item has been taken as the base product and from there generates the rest of the products depending on the variability.
In the next pages is the configuration of each of the products.




![Deployment structure-Page-3 drawio (5)](https://user-images.githubusercontent.com/31322102/156938541-c0bf2052-715d-4bf0-b0a6-9c91573369ce.png)



![Deployment structure-Page-3 drawio (2)](https://user-images.githubusercontent.com/31322102/156938400-4cf85cff-5235-4b51-ba26-4c92b8bfdd71.png)



