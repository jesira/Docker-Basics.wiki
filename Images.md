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

12.docker rmi **image-name**
>to remove an existing image

13.docker rmi -f **image-name**
>to force remove an existing image when the image has containers

14.docker inspect **image-name|id**
>to get all the information of the image

15.docker history **image-name|id**

***

16. docker ps
> show all the running containers

17. docker ps -a
> show all the running and not running containers

18. docker start **ContainerName/ID**
> starts a specific container

19. docker stop **ContainerName/ID**
> stops a specific container

20. docker pause **ContainerName/ID**
> pauses a specific container

21. docker unpause  **ContainerName/ID**
> unpauses a specific container

22. docker top ContainerName/ID


23. docker stats ContainerName/ID


24. docker attach ContainerName/ID


25. docker kill ContainerName/ID


26. docker rm ContainerName/ID




-a = all , -f = filter , -q = quiet.

***
:+1: **run** runs an image and creates a new container 
:+1: **start** starts a specific container.









