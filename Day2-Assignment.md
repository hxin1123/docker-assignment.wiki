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
* List Volumes:
```
docker volume ls
```

## 2. Running a Docker Container with the Volume
* Run a Container:
```
docker run -it --name my_first_container -v my_volume:/data alpine
```
This starts an Alpine Linux container named my_first_container. The volume my_volume is mounted to /data inside the container.

## 3. Writing a File to the Volume
* Within the Container:
  * Navigate to the mounted volume:
```
cd /data
```
  * Create and write to a text file:
```
echo "Hello, Docker Volumes!" > hello.txt
```
  * List files to confirm:
```ls```

## 4. Transferring Volume to a New Container
* Remove the First Container:
  * Exit the container's shell:
```
exit
```
  * Remove the container:
```
docker rm my_first_container
```
* Create and Run a New Container:
```
docker run -it --name my_second_container -v my_volume:/data alpine
```
This starts another Alpine container (my_second_container) with the same volume attached.

5. Verifying Data Persistence
* In the New Container:
  * Navigate to /data:
```
cd /data
```
  * List files to verify the presence of hello.txt:
```ls```
  *  View the contents of the file:
```
cat hello.txt
```





