Intro

## que es gcp y 2.1 Creacion bucket GCp--- pegar imagenes

2.2 obtnr credenciles

##  Cambios vs proucto 1

3.1 creacion archivo de credenciales y pegarlo en la raiz

 meciona por items el archivo cambiado y mostrar la imagen

## Execution

Mostrar resultado final


















This variability is based on the [Product 1](https://github.com/vlondonoo/todo-app-output-docker/wiki/Product-1:-MySQL,-image-local-storage,-debian), here instead of using the local storage to save the images for the images feature, to store in Cloud with Google Cloud Platform (GCP), this configuration is in [gcp-images](https://github.com/vlondonoo/todo-app-output-docker/tree/gcp-images) branch.

For this was created a new bucket in GCP that will save all the images set in the running todo-app 

![image](https://user-images.githubusercontent.com/31322102/154851706-a9bed87d-5b74-4343-a921-9313b79e3e4f.png)

To run this was needed to add some extra configuration related to the personal GCP credentials, to do this is the [GCP documentation](https://cloud.google.com/appengine/docs/flexible/nodejs/using-cloud-storage)

as the following image, the JSON file configurated are the credentials generated from GCP

![image](https://user-images.githubusercontent.com/31322102/154852008-32a00579-e8f3-4ff0-90ca-c5deee995a74.png)



The image saved in the cloud storage looks like the one was loaded for the task

![image](https://user-images.githubusercontent.com/31322102/154852714-8dac2483-65f0-45b4-a299-b7cbca4a5522.png)


![image](https://user-images.githubusercontent.com/31322102/154852858-961a3293-94a8-4e6e-ace0-7bd86e2218a2.png)

