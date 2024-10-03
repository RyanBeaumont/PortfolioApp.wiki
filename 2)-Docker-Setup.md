# Docker Setup

This page covers a what docker is, the basic docker commands needed to run docker containers and use images, and basic tasks that can be accomplished using Docker Desktop.  First make sure to download Docker Desktop from: https://www.docker.com/products/docker-desktop/ , and, if using Windows, run `wsl --install` to use Linux commands in Windows.

# Table of Contents

1. [What is Docker?](#what-is-docker)
2. [Pulling and Running a Pre-made Image](#pulling-and-running-a-pre-made-image)
3. [Basic Container Commands](#Basic-Container-Commands)
4. [Container and Image handling (Advanced Commands)](#Container-and-Image-handling-(Advanced-Commands))

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. [Containers](#Containers)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. [Images](#Images)

5. [Docker Information](#Docker-Information)
6. [Docker Desktop](#Docker-Desktop)

## What is Docker?

Docker is a program that allows users to run programs in an isolated environment known as containers.  This is to ensure bugs do not occur due to different working development environments (different hardware).  It also provides the ability to pull Images.  Images are packages for programs that include all required libraries and dependencies for the program to run.  The combination of Image and Container allows developers to have a unified development environment without worry of hardware interference or a missing dependency.
 
## Pulling and Running a Pre-made Image:

* Pulling an image:
`docker pull image/directory`

* Running the image and creating a new container:
`docker run -it -p 3000:3000 -v ${pwd}:/workspace username/image_name`

> docker run: starts a new container from the image

> -it: creates the interactive terminal

> -p 3000:3000: sets port 3000 as the mapped port in the container

> -v ${pwd}:/workspace: mounts host machine to /workspace in container

> username/image_name: which image to use


## Basic Container Commands

* List current running containers:
`docker ps`

> ![image](https://github.com/user-attachments/assets/be542d5e-09e9-4add-9339-508f7dfeffed)

> (Above) No Docker container running

> ![image](https://github.com/user-attachments/assets/9daa2dcd-abcd-4b1d-a12b-e894d3af2077)

> (Above) Docker container running


* List all running containers:
`docker ps -a`

> ![image](https://github.com/user-attachments/assets/f04fa5f3-a9dd-48bd-ae02-dfeae14a331c)

* Start a docker container:
`docker start container_id_or_name`
> ![image](https://github.com/user-attachments/assets/c5ae2b03-c195-4e4b-8124-df9e21324935)

* enter running container:
`docker exec -it container_id_or_name`
or
`docker attach container_id_or_name`
> ![Screenshot 2024-09-30 173426](https://github.com/user-attachments/assets/cd47881e-73e6-4242-b330-bf1de65158b3)

> Highlighted in Green, displays that you are in current working environment/container.


* Stop a docker container:
`docker stop container_id_or_name`

> ![image](https://github.com/user-attachments/assets/73b93387-9212-42af-bca9-6fbb38891e79)

* Restart a docker container:
`docker restart container_id_or_name`

> ![image](https://github.com/user-attachments/assets/7150863c-d20f-4a4d-806f-5ead1ea1952b)

## Container and Image handling (Advanced Commands)

### Containers

* Remove a container:
`docker rm container_id_or_name`

* Remove a running container:
`docker rm -f container_id_or_name`

* Copy a file from host to container:
`docker cp target container_id_or_name:source`

* Copy a file from container to host:
`docker cp container_id_or_name:source target`

* Rename a container:
`docker rename old_name new_name`

* create an image from a container:
`docker commit container`

### Images

* Download an image:
`docker pull image_name`

* Upload to repository (DockerHub)
`docker push image_name`

* Remove an image:
`docker rmi image_name`

* List all images:
`docker image`

* Build image from Dockerfile:
`docker build -t image_name directory`

* Tag an image:
`docker tag image_name new_image`

## Docker information

* Show container log:
`docker logs container_id_or_name`

* Show container processes:
`docker top container_id_or_name`

* Show stats of running container:
`docker stats`

* Show version of Docker:
`docker version`

* Show modified files in container:
`docker diff container_id_or_name`

## Docker Desktop

Docker Desktop is an excellent way to achieve certain docker functions using a visual UI instead of the command line.

* An alternate way to start a container is through the docker desktop app.  Go to containers and press play.
![image](https://github.com/user-attachments/assets/d1fc841f-2f28-40dd-a35e-c902c4d8fc06)

* The best use of Docker Desktop is container inspection.  As Logs, Files, Stats, and more can be viewed by clicking on the container name.
![image](https://github.com/user-attachments/assets/1395ce8b-5ae3-4036-bfe4-a86217f78474)
![image](https://github.com/user-attachments/assets/8e21c546-cc5c-4573-a9e1-93b0fa0496dd)


