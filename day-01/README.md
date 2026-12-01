# Day 1: Docker Setup, Research & First Containers

## Objectives
- Docker installed and running
- First container launched

## Task 1: Research

### What is Docker?
Docker is an open-source platform for building, deploying, running, updating, and managing containerized applications.

Instead of spinning up full virtual machines, Docker runs lightweight, isolated containers that share the host OS kernel while packaging the application and its dependencies together.

### What problem does Docker solve?
Different machines and environments often have different runtime versions, dependencies, or libraries. This can make an app work on one machine and fail on another, or collide with other projects on the same laptop.

Containers package an app together with everything it needs to run, so it behaves the same way on every machine that has Docker.

### Image vs. Container

**Image:** An immutable, layered, read-only package containing everything a container needs to start. Once built, an image never changes, and its layers can be shared across multiple containers and images.

**Container:** A running (or started) isolated process made from an image. It has its own isolated filesystem, network, and process space, and runs independently from the rest of the computer. If you delete it, the container and any changes made inside it are gone, while the image stays untouched.

### Why "containerization" and not "virtualization"?
Virtualization uses a hypervisor to divide physical hardware so multiple virtual machines (VMs) can run at once. Each VM acts like a separate computer and boots its own full operating system with its own kernel. This gives strong hardware-level isolation but adds size and slows startup.

Containerization takes a lighter approach. Instead of running a full guest OS for every app, containers run as isolated processes that share the host machine's kernel. With no separate OS to boot, containers start much faster (often in about a second) and let you run more workloads on the same machine. Containers are often used instead of VMs when full hardware isolation isn't needed, and are commonly run inside VMs in cloud environments.

### Where are Docker images stored before reaching your computer?
In online libraries called registries, most commonly Docker Hub (Docker's default public registry). Docker Hub groups images into repositories (one per app or tool, like `ubuntu` or `node`) and uses tags (like `latest` or a version number) so your computer can download the exact version it needs.

## Task 2: Prepare Your Machine
Checking whether Docker is already installed on my Linux system.

### Commands Run
`docker --version`: Printed the installed Docker version.

`which docker`: Showed the file path to the Docker binary.

![docker-version-output](assets/docker-version-output.png)

## Task 3: Checking if Docker is Alive
Checking that the Docker service is running and healthy.

### Commands Run
`docker info`: Displayed system-wide Docker details (containers, images, storage driver, and daemon status).

![docker-info-output](assets/docker-info-output.png)

## Task 4: Running Your First Container

### Commands Run
`docker run hello-world`: Docker didn't have the image locally, so it pulled it from Docker Hub, created a container, printed its message, and exited.

![docker-run-output](assets/docker-run-output.png)

`docker run -it ubuntu bash`: Started an interactive Ubuntu container and opened a bash shell inside it. I left the shell with `exit` (Ctrl+D also works).

![docker-run-ubuntu-bash-output](assets/docker-run-ubuntu-bash-output.png)

## Task 5: Investigating Your Environment

### Commands Run
`docker images`: Listed images stored locally on my machine.

![docker-images-output](assets/docker-images-output.png)

`docker ps -a`: Listed all containers (running and stopped).

![docker-ps-a-output](assets/docker-ps-a-output.png)

`docker ps`: Listed only currently running containers.

`docker ps -a -f "status=exited"`: Listed only containers that have exited.

![docker-ps-a-status-exited-output](assets/docker-ps-a-status-exited-output.png)

## Task 6: Clean Up

### Commands Run
`docker container prune`: Removed all stopped containers.

`docker image prune -a`: Removed all images not used by any container. Stopped containers still count as "using" an image, so I ran `container prune` first to make those images eligible for removal.

## Outcome
Docker is installed and healthy, and I ran my first containers (`hello-world` and an interactive Ubuntu shell). I also listed containers and images, then cleaned everything up.

## Key Takeaways
- An image is the blueprint and a container is a running instance of it. Deleting a container never touches the image.
- Containers share the host kernel, which is why they start in about a second compared to a full VM boot.
- Cleanup order matters: prune containers first, then images.