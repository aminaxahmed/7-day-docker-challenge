# Day 2: Build Your Own Whale 🐳 - Custom Images with Dockerfile

## Objectives

- Create a simple HTML webpage served with Apache.
- Build a custom Docker image.
- Run a container from the image.
- View the website in a web browser
- Inspect and manage the running container.

## Task 1: Research

**Image vs Container:** An image is a template created using a dockerfile for an app and everything it needs to run. A container is a running instance of that image.

**Dockerfile:** A text file that tells docker how to build images

**Why Docker can't build without a Dockerfile:** Docker won't have instructions for the base image, files to include or how to start the app, so there is nothing to build from.

**Changing a HTML file after building an image:** The container keeps showing the old page until the image is rebuilt.

## Task 2: The Dockerfile

```dockerfile
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/
```

- `FROM`: sets the base image, here the official Apache image.
- `COPY`: copies my `index.html` into the image.
- Apache serves files from `/usr/local/apache2/htdocs/`, which is set by the `httpd` image. 

## Task 3: Building the Docker Image

```bash
docker build -t my-whale-site .   # build image from dockerfile and name it
docker images                     # list local images to confirm it exists
```

`-t` names the image and `.` tells Docker to use the current folder.

![Image build](assets/building-docker-image.png)

## Task 4: Running the Container

```bash
docker run -d -p 8080:80 --name whale-zero my-whale-site   # run in background, map port 8080 to port 80
docker ps                                                  # confirm container is up
```

`-p 8080:80` forwards port 8080 on my machine to port 80 inside the container, where Apache listens.

![Container running](assets/container-running.png)

## Task 5: Verify in Browser

![Website running at localhost:8080](assets/browser-check.png)

- **Container running:** yes, `docker ps` shows my container in the list of containers.
- **Image exists:** yes, my image is listed in `docker images`.
- **Ports mapped correctly:** yes, 8080 to 80.

**Changing the HTML file after building image**
After editing `index.html` and refreshing the page, it still showed the old text. The file was copied into the image at build time, so the running container serves that snapshot and doesn't see the changes.

To get the change live, I rebuilt the image and replaced the container:

```bash
docker stop whale-zero                                   # stopped the running container
docker rm whale-zero                                     # deleted it so the name is free again
docker build -t my-whale-site .                          # rebuilt the image with the new HTML
docker run -d -p 8080:80 --name whale-zero my-whale-site # started a fresh container from the new image
```

After a refresh, the new text showed up.

## Task 6: Clean Up

```bash
docker stop whale-zero      # stop container
docker rm whale-zero        # remove container
docker rmi my-whale-site    # remove image (container must go first)
```

![Cleanup](assets/process-cleanup.png)
 

