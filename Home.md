Welcome to the docker-assignment wiki!
## Assignment 2: Serving runway game

### Description:

Your task is to serve the given 2048 game using nginx on docker.

Github repo - https://github.com/chandradeoarya/2048

Steps:

- Launch the docker container nginx
- Go inside the container and update the required files to serve this game.
- Do the [port mapping from the Docker container to the host](https://docs.docker.com/config/containers/container-networking/) so you can view the game in your browser.

### Steps:
# Docker Setup Guide for Serving the 2048 Game

#### Step 1: Clone the GitHub Repository
First, you need to clone the 2048 game repository to your local machine. Open your terminal or command prompt and run:

```bash
git clone https://github.com/chandradeoarya/2048.git
```

#### Step 2: Create a Dockerfile
In the root of the newly cloned `2048` directory, create a file named `Dockerfile`. This file will contain instructions to build your Docker image. Use the following content for your Dockerfile:
vi Dockefile

```Dockerfile
# Use Nginx official image as the base image
FROM nginx:alpine

# Copy the contents of the 2048 game into the directory served by Nginx
COPY ./2048 /usr/share/nginx/html
```

#### Step 3: Build the Docker Image
To build a Docker image from your Dockerfile, run the following command in the directory where the Dockerfile is located:

```bash
docker build -t nginx-2048 .
```

#### Step 4: Run the Docker Container
Once the Docker image is built, run it as a container with the following command:

```bash
docker run -d -p 8080:80 nginx-2048
```

#### Step 5: Access the Game in Your Browser

After starting the Docker container, you can access the 2048 game through your web browser. To do this, open your browser and navigate to the following URL:

```
http://localhost:8080/
```

This URL directs your browser to port 8080 on your local machine, where the Docker container's Nginx server is serving the 2048 game. You should now see the game interface, ready to play.

## Assignment 1
Demonstrate a clear understanding of the basic concepts of Docker volumes.

Steps:
Create a Docker volume and list it using the docker volume ls command.
Run a Docker container and attach the volume created in step one.
Inside the container, write a simple text file to the attached volume.
Remove the container created in step two, and create a new container and attach it to the same volume.
Verify the existence of the text file written in step three in the new container

### Steps by steps instruction:

#### Creating and Listing a Docker Volume
* Create a Volume:
```
docker volume create my_volume
```

