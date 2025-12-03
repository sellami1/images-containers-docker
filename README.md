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

## 📁 Repository Structure
```
├── README.md                 # This file
├── Lab2-Guide.pdf           # Original lab manual (French)
├── commands-cheatsheet.md   # Docker commands reference
├── step-by-step-guide.md    # Detailed walkthrough
└── solutions/               # Sample solutions and outputs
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