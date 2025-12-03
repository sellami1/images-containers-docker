# Docker Lab 2: Images & Containers

## 📋 Lab Overview
This repository contains the practical exercises and documentation for **Lab 2: Docker Images and Containers**, part of the DevOps & Cloud Deployment course at ISET Tozeur (TI – Masière DevOps & Cloud).

## 🎯 Lab Objectives
By completing this lab, you will learn to:
- Download, list, and delete Docker images
- Create custom images from existing containers
- Explore Docker image layers
- Publish images to Docker Hub
- Create, start, stop, and remove Docker containers
- Execute commands inside running containers
- Manage container resources (CPU, memory)

## Demos


### Docker version & login
![](demos/0.jpg)

### Docker image pulling (nginx)
![](demos/1.jpg)
![](demos/2.jpg)

### Docker image running (nginx)
![](demos/4.jpg)

### Docker --all containers
![](demos/5.jpg)

### Docker container removal
![](demos/6.jpg)

### Docker new ubuntu image installed
![](demos/7.jpg)

### Ubuntu container cmd execution (curl's version)
![](demos/8.jpg)

### Ubuntu container cmd execution without container access
![](demos/9.jpg)

### Running container with mem & cpu restriction
![](demos/10.jpg)

### Container's stats
![](demos/stats.gif)

### Creating an image from a container
![](demos/11.jpg)

### Pushing image to DockerHub
![](demos/12.jpg)

### DockerHub repos (image pushed successfully)
![](demos/13.jpg)

---

## 📁 Repository Structure
```
├── README.md                 # This file
└── demos/                   # Demo media
```

## 🚀 Getting Started

### Prerequisites
- Docker installed on your machine
- Docker Hub account (for publishing images)
- Basic command-line knowledge

### Installation
1. Verify Docker installation:
   ```bash
   docker --version
   ```
2. Log in to Docker Hub:
   ```bash
   docker login
   ```

## 🛠️ Key Commands Covered
```bash
# Image operations
docker pull <image>
docker images
docker rmi <image>
docker history <image>

# Container operations
docker run [options] <image>
docker start/stop/restart <container>
docker rm <container>
docker ps [-a]

# Container interaction
docker exec <container> <command>
docker run -it <image> bash

# Image creation and publishing
docker commit <container> <new-image>
docker tag <image> <username>/<image>
docker push <username>/<image>

# Resource management
docker run --memory="256m" --cpus="1" <image>
docker stats
```

## 💡 Tips for Success
1. **Read carefully**: Each step in the lab manual has specific instructions
2. **Experiment**: Try variations of commands to understand their effects
3. **Document**: Take notes of command outputs and any errors encountered
4. **Clean up**: Remove unused containers and images to free up space
5. **Verify**: Always check the status after each operation (e.g., `docker ps`, `docker images`)

## 📚 Resources
- [Official Docker Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Command Reference](https://docs.docker.com/engine/reference/commandline/cli/)

---

**Course**: DevOps M1
**Institution**: ISET Tozeur  
**Academic Year**: 2025/2026  
**Instructor**: Haithem HAFSI  

*Note: The original lab manual is in French. This README provides an English overview for broader accessibility.*