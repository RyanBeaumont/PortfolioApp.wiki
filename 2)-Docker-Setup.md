# Pulling and Running a pre-made image:

_**Pulling an image:**_

`docker pull image/directory`

_**Running the image and creating a new container:**_ 

`docker run -it -p 3000:3000 -v ${pwd}:/workspace username/image_name`

## Basic Container Commands

_**List current running containers:**_

`docker ps`

_**List all running containers:**_

`docker ps -a`