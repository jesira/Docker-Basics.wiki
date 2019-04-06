### :100: Images are the templates used to create docker containers.
## the commands are written on the image to create that container
### :100: Images are layered file systems
### :100: Container is a running instance of an image
### :100: Images are stored in a registry. i.e: dockerhub 

# Creating a container from an existing image :+1: 
1.docker images --help
> usage of docker images command

2.docker images
> list out all the images of the system

3.docker images -q
> list out all the image ids of the system

4.docker images -f "dangling=false"
> Shows the images that are not associated with any container

5.docker images -f "dangling=true"
> Shows the images that are associated with any container

6.docker images -f "dangling=true" -q
> Shows the image ids that are associated with any container

7.docker images -f "dangling=false" -q
> Shows the image ids that are not associated with any container

8.docker pull **image-name**    
> pull image from dockerhub

9.docker pull **image-name** : **tagname**
> pull image from dockerhub with tagname. i.e: version or anything that is specified

10.docker run **image-name**
> by running an image we create a container out of an image

### to run that container we need to write another command
11.docker run --name **container-name** -it **image-name** bash(for opening the bash if it is ubuntu)

### Open another terminal and write docker ps to see the running containers

11.docker rmi **image-name**
>to remove an existing image

12.docker rmi -f **image-name**
>to force remove an existing image when the image has containers

12.docker inspect **image-name|id**
>to get all the information of the image





-a = all , -f = filter , -q = quiet.











