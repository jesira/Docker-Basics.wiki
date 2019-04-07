## :100:  A text file with instructions to build image
## :100: Automation of Docker Image Creation

### How to create Dockerfile and How to build image from Dockerfile :+1: 
**FROM**
**RUN**
**CMD**

***
**Getting base image using FROM keyword.**

**if we don't want to use a base image then write 'FROM SCRATCH'**

**'SCRATCH' is an empty image to build an image from scratch.**

1.FROM ubuntu

**Optional but best practice to write maintainer so that who wrote the file can be easily found :- **

2.MAINTAINER Jesira Sultana </jesiraruhi@yahoo.com>/

**To run the command on the image**

3.RUN apt-get update

**To run something on the command line during container creation** 

4.CMD ["echo","Hello!!!!!!!!!! from my first docker image"]

# The difference between RUN  and CMD is:- RUN gets executed during the building of the image .... Command given inside CMD will only be executed when you create a container out of the image.

 
***

Step 1 : Create a file named Dockerfile

Step 2 : Add instructions in Dockerfile

Step 3 : Build dockerfile to create an image

Step 4 : Run image to create a container


***


# COMMANDS:-

**docker build**

**docker build -t  ImageName:Tag   directory-Of-Docekrfile**

**docker run image**
