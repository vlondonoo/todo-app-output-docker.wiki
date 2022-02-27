This is the fourth product configured, this is based on local Storage [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian) which is derivated from  [todo app](https://github.com/vlondonoo/todo-app) project.
This time the storage is in cloud using google cloud platform instead of being in the local with a bucket, this configuration can be found in [gcp-images](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images) branch

## What is google cloud platform(GCP)?:
[Google Cloud Platform](https://www.ucloudstore.com/google-cloud-platform/) is Google's massive cloud infrastructure, which operates the traffic and work of all Google users. Its services are mainly based on the creation and implementation of applications and websites with Google.

1. What is a bucket?
  
   [Buckets](https://cloud.google.com/storage/docs/key-terms#:~:text=Buckets%20are%20the%20basic%20containers,folders%2C%20you%20cannot%20nest%20buckets.) are the basic containers that hold your data. Everything that you store in Cloud Storage must be contained in a bucket.

2.  Credentials

  To run the project in the local environment is needed to get credentials that identify the project and the user that is trying to get access to the storge either to save or delete the images uploaded from the todo app, this credential generate a JSON file, the credentials can be created using this [web page](https://cloud.google.com/appengine/docs/flexible/nodejs/using-cloud-storage).

##  Changes with respect to product 1

 Instead of using the local environment to save and delete different images, to set in the up and run application deployed with cloud storage is needed to change some files in the code doing specific modifications based on [GCP configuration](https://cloud.google.com/storage/docs/reference/libraries#client-libraries-usage-nodejs). The changes from the different files are in the following images:
 
  1. **package.json**
     This file is found in the project root of the gcp-images branch in this todo-app-output-docker repository.


     ![image](https://user-images.githubusercontent.com/31322102/155898028-22d3b624-87ec-4108-b95a-d9f569ebea5a.png)

     This is to install gcp package to work into the project.

  1. **list.ejs**
    This file is found in the project todo-app-output-docker/views/todo/list.ejs path of the gcp-images branch in this todo-app-output-docker repository.
  

  ![image](https://user-images.githubusercontent.com/31322102/155899872-24f2a807-ea6d-4e80-9b33-53ceb9303d38.png)


  The red lines are referring to the last code to read the images from local storage, the green ones are the ones modified to read from the cloud.
  The changes made here are about the location of the images to show them on the website because for this case are pointing to the cloud URL and it should read them from there




  3. **todoController.js**

   This file is found in the project todo-app-output-docker/controllers/todoController.js path of the gcp-images branch in this todo-app-output-docker repository.

  ![image](https://user-images.githubusercontent.com/31322102/155900038-4bd9ffdd-d6bd-4238-a503-4b6024cd01dc.png)

   The _service key_ is referring to the JSON created with the credential that comes from GCP set the credential item above.
   The bucket reference the name of the bucket created in GCP

   The following image indicates the name of the bucket already set in GCP

   ![image](https://user-images.githubusercontent.com/31322102/154851706-a9bed87d-5b74-4343-a921-9313b79e3e4f.png)

   Additionally, the add function in the controller to save the images is configured with the code:

 ![image](https://user-images.githubusercontent.com/31322102/155900410-c672ec0a-c30d-4b3a-b0d4-ed0a5ac4b8d7.png)

## Execution

1. Install [docker](https://docs.docker.com/desktop/) in the local environment. 
1. Download this project from the [gcp-images branch](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images).
1. Configure the .env file which is at the root of the project, setting the user and password MySQL credentials as user and password.
1. In the terminal go to project the root path and run the command `docker-compose up`.
1. Go to _localhost:3000_ or the URL or the port that is exposed in the Dockerfile and todo project is up to be used and it should look like the image below:

![image](https://user-images.githubusercontent.com/31322102/155895114-1092bf01-76c6-4fc0-aecf-fdcc3543dde0.png)



















This variability is based on the [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian), here instead of using the local storage to save the images for the images feature, to store in Cloud with Google Cloud Platform (GCP), this configuration is in [gcp-images](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images) branch.

For this was created a new bucket in GCP that will save all the images set in the running todo-app 

![image](https://user-images.githubusercontent.com/31322102/154851706-a9bed87d-5b74-4343-a921-9313b79e3e4f.png)

To run this was needed to add some extra configuration related to the personal GCP credentials, to do this is the [GCP documentation](https://cloud.google.com/appengine/docs/flexible/nodejs/using-cloud-storage)

as the following image, the JSON file configurated are the credentials generated from GCP

![image](https://user-images.githubusercontent.com/31322102/154852008-32a00579-e8f3-4ff0-90ca-c5deee995a74.png)



The image saved in the cloud storage looks like the one was loaded for the task

![image](https://user-images.githubusercontent.com/31322102/154852714-8dac2483-65f0-45b4-a299-b7cbca4a5522.png)


![image](https://user-images.githubusercontent.com/31322102/154852858-961a3293-94a8-4e6e-ace0-7bd86e2218a2.png)

