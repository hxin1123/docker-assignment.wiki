# Assignment 1
Demonstrate a clear understanding of the basic concepts of Docker volumes.

## Steps:
Create a Docker volume and list it using the docker volume ls command.
Run a Docker container and attach the volume created in step one.
Inside the container, write a simple text file to the attached volume.
Remove the container created in step two, and create a new container and attach it to the same volume.
Verify the existence of the text file written in step three in the new container.

# steps by steps

## 1. Creating and Listing a Docker Volume
* create volume:
```
docker volume create my_volume
```


