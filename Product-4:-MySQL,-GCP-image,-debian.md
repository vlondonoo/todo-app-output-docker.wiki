This **Product 4** i based on [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian).
The todo images will be saved in **cloud** using google cloud platform with a bucket, instead of saving them in a local folder; this configuration can be found in [gcp-images](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images) branch, and The following figure is the configuration for this specific product.





![Deployment structure-Page-2 drawio (4)](https://user-images.githubusercontent.com/31322102/156936180-afccd497-cfe2-4997-9cbb-f841b125b02f.png)

















## What is google cloud platform(GCP)?:

[Google Cloud Platform](https://www.ucloudstore.com/google-cloud-platform/) is Google's massive cloud infrastructure, which operates the traffic and work of all Google users. Its services are mainly based on the creation and implementation of applications and websites with Google.

### 1. What is a bucket?
  
   [Buckets](https://cloud.google.com/storage/docs/key-terms#:~:text=Buckets%20are%20the%20basic%20containers,folders%2C%20you%20cannot%20nest%20buckets.) are the basic containers that hold your data. Everything that you store in Cloud Storage must be contained in a bucket.

### 2.  Credentials

  To run the project in the local environment is needed to get _credentials_ because they identify _the project_ and the _user_ that is trying to get access to the storge, either to save or delete the images uploaded from the todo app, these credentials generate a _JSON file_, which should be saved at the root of the project and later on is going to be used in the controller file, the credentials can be created using this [web page](https://cloud.google.com/appengine/docs/flexible/nodejs/using-cloud-storage).

##  Changes from product 1

 Instead of using the local environment to save and delete different images, to set in the up and run application deployed with cloud storage is needed to change some files in the code doing specific modifications based on [GCP configuration](https://cloud.google.com/storage/docs/reference/libraries#client-libraries-usage-nodejs). The changes from the different files are in the following images and the red boxs specify the changes in comparasion with **Product 1**
 
  ### 1. **package.json**

   The file is found at [todo-app-output-docker/package.json](https://github.com/vlondonoo/todo-app-output-docker/blob/gcp-images/package.json) from gcp-images branch in this todo-app-output-docker repository.


   ![image](https://user-images.githubusercontent.com/31322102/155898028-22d3b624-87ec-4108-b95a-d9f569ebea5a.png)

   This change is a new package neede to work with **GCP**, to install gcp package run `npm install` command.

 ###  2. **list.ejs**

  The file is found at [todo-app-output-docker/views/todo/list.ejs](https://github.com/vlondonoo/todo-app-output-docker/blob/gcp-images/views/todo/list.ejs) path of the gcp-images branch in this todo-app-output-docker repository.
  
![image](https://user-images.githubusercontent.com/31322102/156943886-69215064-31fe-4328-a02e-7879cb1a3420.png)



  The red lines are specifying the last code to read the images from local storage, the green ones are the ones modified to read from the cloud.
  The changes made here are about the location of the images to show them on the website because for this case are pointing to the cloud URL and it should read them from there




###   3. **todoController.js**

   The file is at [todo-app-output-docker/controllers/todoController.js](https://github.com/vlondonoo/todo-app-output-docker/blob/gcp-images/controllers/todoController.js) path of the gcp-images branch in this todo-app-output-docker repository.
The geen images code in the figures are the added code and the red code it is the one deleted

  ![image](https://user-images.githubusercontent.com/31322102/156943369-daf6edc6-4546-4496-ba7d-b8fb5c636b75.png)


   The _service key_ is referring to the JSON created with the credential that comes from GCP set the credential item above.
   The bucket reference the name of the bucket created in GCP

   The following image indicates the name of the bucket already set in GCP

   ![image](https://user-images.githubusercontent.com/31322102/154851706-a9bed87d-5b74-4343-a921-9313b79e3e4f.png)

   Additionally, the _add_ function in the controller to save the images is configured with the code:

 ![image](https://user-images.githubusercontent.com/31322102/156943433-7cb40d7b-e5b2-41ab-8fbe-94101a54afc4.png)


 The variable _bucketUrl_ is the one that has the information where the images should be saved
_bucketUrl_

For the _delete_ function also was added some new code to delete the images from the GCP bucket


![image](https://user-images.githubusercontent.com/31322102/156944057-df3e9901-7f6d-478e-a09a-d86fa4ff4978.png)



## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [gcp-images](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images) branch.
1. Configure the .env file which is at [todo-app-output-docker/.env.docker.example,](https://github.com/vlondonoo/todo-app-output-docker/blob/gcp-images/.env.docker.example), setting the _username_ and _password_ MySQL credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to `localhost:3000` or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)


Using the up and running application and saving images for the task created the image created in the task looks like the following image

![image](https://user-images.githubusercontent.com/31322102/154852714-8dac2483-65f0-45b4-a299-b7cbca4a5522.png)


The image saved in the cloud storage looks like the one was loaded for the task




![image](https://user-images.githubusercontent.com/31322102/154852858-961a3293-94a8-4e6e-ace0-7bd86e2218a2.png)

