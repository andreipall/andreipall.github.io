---
layout: post
title:  "Docker Images and Containers - Essential Commands and How to Use Them"
date:   2026-12-12 10:46:56
categories: Linux
description: Docker Images and Containers - Essential Commands and How to Use Them
keywords: [Andrei Pall, blog, freebsd, linux, framework]
excerpt: Docker is a popular platform that allows developers to build, package, distribute, and run applications inside isolated environments called containers.
---
## **Introduction**

Docker is a popular platform that allows developers to build, package, distribute, and run applications inside isolated environments called **containers**. Containers make it easier to deploy applications consistently across different environments, such as development, testing, and production.

Two of the most important concepts in Docker are **images** and **containers**:

- **Docker Image:** A read-only template containing everything needed to run an application, including application code, dependencies, libraries, and configuration files.
- **Docker Container:** A running or stopped instance of a Docker image. Containers provide an isolated environment in which applications can execute.

Understanding how to manage Docker images and containers is essential for anyone working with Docker.

This article explains the most commonly used Docker commands for managing images and containers, together with practical examples.

## **1. Managing Docker Images**

Docker images are the building blocks of containers. Before running an application inside a container, you usually need to download an existing image or create your own.

### **1.1. Downloading an Image**

```
docker pull IMAGE_NAME
```

This command downloads an image from a Docker registry, such as Docker Hub.

**Example:**

```
docker pull nginx
```

This downloads the latest available Nginx image.

You can also specify a particular version using a tag:

```
docker pull nginx:1.27
```

Here, `1.27` represents the image tag.

### **1.2. Listing Available Images**

```
docker images
```

This command displays all Docker images stored locally on your machine.

Example output:

```
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        latest    abc123456789   2 weeks ago   192MB
ubuntu       latest    def987654321   3 weeks ago   78MB
mysql        8.0       ghi456789123   1 month ago   600MB
```

The output contains the following information:

- **REPOSITORY:** The name of the image.
- **TAG:** The version of the image.
- **IMAGE ID:** A unique identifier for the image.
- **CREATED:** When the image was created.
- **SIZE:** The storage space occupied by the image.

### **1.3. Inspecting an Image**

```
docker image inspect IMAGE_NAME
```

This command displays detailed information about a Docker image, including its configuration, architecture, environment variables, layers, and metadata.

**Example:**

```
docker image inspect nginx
```

This is useful when you want to understand how an image is configured.

### **1.4. Removing an Image**

```
docker rmi IMAGE_NAME
```

This command removes an image from your local Docker environment.

**Example:**

```
docker rmi nginx
```

You can also remove an image using its ID:

```
docker rmi abc123456789
```

**Important:** Docker may prevent you from removing an image if a container still references it. You may need to remove the associated container first.

### **1.5. Tagging an Image**

```
docker tag SOURCE_IMAGE TARGET_IMAGE
```

This command creates another tag for an existing image. It is commonly used when preparing images for distribution through a registry.

**Example:**

```
docker tag nginx mynginx:v1
```

The image can now also be referenced as `mynginx:v1`.

### **1.6. Building an Image**

```
docker build -t IMAGE_NAME .
```

This command builds a Docker image using instructions defined in a file named `Dockerfile`.

**Example:**

```
docker build -t myapp:v1 .
```

Explanation:

- `docker build`: Builds a new Docker image.
- `-t`: Assigns a name and tag to the image.
- `myapp:v1`: The image name and version.
- `.`: Specifies the current directory as the build context.

### **1.7. Saving an Image to a File**

```
docker save -o IMAGE_FILE.tar IMAGE_NAME
```

This command exports a Docker image into a TAR archive.

**Example:**

```
docker save -o nginx.tar nginx
```

This is useful when transferring Docker images between machines without downloading them again.

### **1.8. Loading an Image from a File**

```
docker load -i IMAGE_FILE.tar
```

This command imports an image previously exported using `docker save`.

**Example:**

```
docker load -i nginx.tar
```

## **2. Managing Docker Containers**

Docker containers are instances of images. They allow applications to run in isolated environments.

Once an image is available, you can create, start, stop, inspect, and remove containers.

### **2.1. Creating and Running a Container**

```
docker run IMAGE_NAME
```

This command creates and starts a new container using the specified image.

**Example:**

```
docker run nginx
```

This starts an Nginx container.

By default, the container runs in the foreground, meaning its output is displayed in the terminal.

### **2.2. Running a Container in the Background**

```
docker run -d IMAGE_NAME
```

The `-d` option stands for *detached mode*. It runs the container in the background.

**Example:**

```
docker run -d nginx
```

This is useful for applications and services that should continue running while you use the terminal for other tasks.

### **2.3. Assigning a Name to a Container**

```
docker run --name CONTAINER_NAME IMAGE_NAME
```

This command assigns a custom name to a container.

**Example:**

```
docker run -d --name webserver nginx
```

The container will be named `webserver` instead of receiving an automatically generated name.

### **2.4. Mapping Container Ports**

```
docker run -d -p HOST_PORT:CONTAINER_PORT IMAGE_NAME
```

Port mapping allows applications running inside containers to be accessed from outside the container.

**Example:**

```
docker run -d -p 8080:80 nginx
```

Explanation:

- `8080`: Port on the host machine.
- `80`: Port inside the container.

You can now access the Nginx server through:

```
http://localhost:8080
```

### **2.5. Listing Running Containers**

```
docker ps
```

This command displays all currently running containers.

Example output:

```
CONTAINER ID   IMAGE   COMMAND   STATUS        PORTS                  NAMES
a1b2c3d4e5f6   nginx   ...       Up 5 minutes  0.0.0.0:8080->80/tcp   webserver
```

### **2.6. Listing All Containers**

```
docker ps -a
```

This command displays all containers, including running, stopped, and exited containers.

This is particularly useful when troubleshooting or looking for previously created containers.

### **2.7. Starting a Stopped Container**

```
docker start CONTAINER_NAME
```

This command starts an existing stopped container.

**Example:**

```
docker start webserver
```

Unlike `docker run`, this command does not create a new container.

### **2.8. Stopping a Running Container**

```
docker stop CONTAINER_NAME
```

This command gracefully stops a running container.

**Example:**

```
docker stop webserver
```

Docker sends a termination signal to the main process and waits for it to shut down before forcibly terminating it if necessary.

### **2.9. Restarting a Container**

```
docker restart CONTAINER_NAME
```

This command stops and then starts an existing container.

**Example:**

```
docker restart webserver
```

It is useful when an application needs to be restarted without creating a new container.

### **2.10. Removing a Container**

```
docker rm CONTAINER_NAME
```

This command removes a stopped container.

**Example:**

```
docker rm webserver
```

To remove a running container, you must stop it first or use the force option:

```
docker rm -f webserver
```

**Warning:** Removing a container deletes its writable container layer. Data stored in volumes or bind mounts is generally preserved.

## **3. Additional Useful Docker Container Commands**

Besides creating and managing containers, Docker provides commands for monitoring and interacting with them.

### **3.1. Viewing Container Logs**

```
docker logs CONTAINER_NAME
```

Displays the output generated by a container.

**Example:**

```
docker logs webserver
```

To continuously monitor new log entries:

```
docker logs -f webserver
```

The `-f` option follows the log output in real time.

### **3.2. Accessing a Running Container**

```
docker exec -it CONTAINER_NAME COMMAND
```

This command executes a command inside an already running container.

**Example:**

```
docker exec -it webserver bash
```

This opens an interactive Bash shell inside the container.

If Bash is not installed, you can try:

```
docker exec -it webserver sh
```

Explanation:

- `exec`: Executes a command inside a running container.
- `-i`: Keeps standard input open.
- `-t`: Allocates a terminal.
- `bash`: The command to execute.

### **3.3. Inspecting a Container**

```
docker inspect CONTAINER_NAME
```

Displays detailed information about a container, including:

- Container configuration.
- Network settings.
- IP address.
- Mounted volumes.
- Environment variables.
- Runtime status.

**Example:**

```
docker inspect webserver
```

### **3.4. Viewing Container Resource Usage**

```
docker stats
```

Displays real-time resource usage statistics for running containers.

It provides information about:

- CPU usage.
- Memory usage.
- Network traffic.
- Block input/output.
- Process IDs.

To monitor a specific container:

```
docker stats webserver
```

### **3.5. Copying Files Between Host and Container**

Docker allows you to transfer files between your computer and a container.

**Copy a file from the host to the container:**

```
docker cp file.txt webserver:/tmp/file.txt
```

**Copy a file from the container to the host:**

```
docker cp webserver:/tmp/file.txt ./file.txt
```

The `docker cp` command is useful when you need to transfer configuration files, logs, or other application data.

### **3.6. Viewing Container Processes**

```
docker top CONTAINER_NAME
```

Displays the processes currently running inside a container.

**Example:**

```
docker top webserver
```

## **4. Cleaning Up Docker Images and Containers**

Over time, Docker can accumulate unused images, stopped containers, and unnecessary resources. Cleaning them up helps free disk space.

### **4.1. Removing All Stopped Containers**

```
docker container prune
```

Removes all stopped containers.

Docker asks for confirmation before performing the operation.

### **4.2. Removing Unused Images**

```
docker image prune
```

Removes dangling images that are not referenced by containers.

To remove all images not used by existing containers:

```
docker image prune -a
```

Be careful when using the `-a` option because images you may want to reuse later can be deleted.

### **4.3. Removing Unused Docker Resources**

```
docker system prune
```

Removes unused Docker resources, including:

- Stopped containers.
- Unused networks.
- Dangling images.
- Build cache.

To remove all unused images as well:

```
docker system prune -a
```

**Important:** These cleanup commands can remove resources you may still need. Review the confirmation prompt before proceeding.

## **5. Difference Between Important Docker Commands**

The following table summarizes some commonly confused commands.

| Command          | Purpose                                       |
| ---------------- | --------------------------------------------- |
| `docker pull`    | Downloads an image                            |
| `docker build`   | Builds an image                               |
| `docker run`     | Creates and starts a container                |
| `docker start`   | Starts an existing container                  |
| `docker stop`    | Stops a running container                     |
| `docker restart` | Restarts a container                          |
| `docker rm`      | Removes a container                           |
| `docker rmi`     | Removes an image                              |
| `docker ps`      | Lists running containers                      |
| `docker images`  | Lists local images                            |
| `docker exec`    | Executes a command inside a running container |
| `docker logs`    | Displays container logs                       |
| `docker inspect` | Displays detailed resource information        |

### **Understanding the Difference Between&#x20;**`docker run`**&#x20;and&#x20;**`docker start`

These two commands are particularly important:

- `docker run` creates a new container from an image and starts it.
- `docker start` starts a container that already exists but is currently stopped.

For example:

```
docker run --name mycontainer nginx
```

Creates a new container named `mycontainer`.

After stopping it:

```
docker stop mycontainer
```

You can start the same container again:

```
docker start mycontainer
```

Running `docker run` again would create another container rather than restart the existing one.

## **6. Practical Example: Running an Nginx Container**

Let's put the commands together in a simple practical exercise.

**Step 1: Download the Nginx image.**

```
docker pull nginx
```

**Step 2: Verify that the image was downloaded.**

```
docker images
```

**Step 3: Create and run a container.**

```
docker run -d --name my-nginx -p 8080:80 nginx
```

**Step 4: Check whether the container is running.**

```
docker ps
```

**Step 5: Open the application in your browser.**

```
http://localhost:8080
```

You should see the default Nginx welcome page.

**Step 6: Check the container logs.**

```
docker logs my-nginx
```

**Step 7: Stop the container.**

```
docker stop my-nginx
```

**Step 8: Start the container again.**

```
docker start my-nginx
```

**Step 9: Remove the container.**

```
docker stop my-nginx
docker rm my-nginx
```

**Step 10: Remove the image if it is no longer needed.**

```
docker rmi nginx
```

[Docker Images Explained: Creation, Containers, Advantages & Disadvantages, with Real-Time Use Cases](https://images.openai.com/static-rsc-4/dxdSSHoNC-E2I_NKYCbc3-cu2lquNY4hnVgi84C8u3cfUds70TdbvgmEV5xoJi32fa3UYTZn3XjQi1Ec2pIN-4-fKt2SC5zM_Y9t2VGHSF_ky9N94SSCiXvkNws1mafAOwz-HxpwOkebqGzmxpkqk_datvqvqrGVfH0ohYqdH2U?purpose=inline)

[clouddevopshub.com](https://www.clouddevopshub.com/blog/ultimate-guide-to-docker-images?utm_source=chatgpt.com)

## **7. Best Practices When Working with Docker**

To manage Docker images and containers efficiently, consider the following recommendations:

1\. **Use specific image tags:** Avoid relying exclusively on `latest`. Specify versions to make deployments more predictable.

2\. **Give containers meaningful names:** Names such as `webserver`, `database`, and `backend-api` make containers easier to identify.

3\. **Use detached mode for background services:** The `-d` option is useful when running web servers, databases, and other long-running applications.

4\. **Monitor container logs:** Use `docker logs` to identify errors and investigate application problems.

5\. **Use volumes for persistent data:** Containers are replaceable, so important application data should be stored in Docker volumes or bind mounts.

6\. **Clean up unused resources:** Regularly remove stopped containers and unnecessary images to save disk space.

7\. **Avoid running containers as root when possible:** Use a non-root user inside containers to improve security.

8\. **Use Dockerfiles:** Automate image creation with Dockerfiles instead of manually configuring containers.

## **Conclusion**

Docker images and containers are fundamental components of containerization. Images provide the templates required to run applications, while containers provide isolated environments in which those applications execute.

Learning commands such as `docker pull`, `docker images`, `docker run`, `docker ps`, `docker stop`, `docker exec`, and `docker rm` provides a solid foundation for working with Docker.

By understanding these commands and practicing them in real scenarios, developers and system administrators can efficiently build, deploy, monitor, and manage containerized applications.

Docker's command-line interface is an essential skill for modern software development, DevOps, and cloud infrastructure management.
