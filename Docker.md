### What is Docker? 

Docker is a tool that allows developers to package applications as well as their dependencies into containers. This container can run anywhere, and on any device, ensuring that the image behaves the same regardless of what OS it is being run on. This is especially useful so that we don't get the "it works on my computer" excuse.

### Docker images vs Docker containers

Think of Docker images as a blueprint and containers as the objects created using that blueprint. The image includes all the instructions, code, and dependencies, while the container is a running instance of that image.

### Dockerhub

Dockerhub is a website where people can share and download containers. A good way to think about it would be as an App Store - but for Docker images.

### What does the `docker compose` command do?

Docker compose allows us to define multi container Docker applications using a single .yml file.
 -`docker compose up`: Will start the containers defined in the compose.yml file.
 -`docker compose down`: Stops and removes containers defined in the compose.yml file.

### Docker run

`docker run` is the command used to start a container from an image.

Example: `docker run hello-world`

### Docker exec

docker exec allows you to run commands inside a running container. Example:

Example: `docker exec -it <container_name> bash` opens a bash shell inside the running container.

### Docker kill

`docker kill` forcefully stops a running container by sending a SIGKILL signal. It can be used when you need to stop a misbehaving container quickly.
Example: ‘docker kill my_container’

## Docker commit

'docker commit' creates a new image from a container's current state. It's useful when you want to save changes made inside a container.
Example: ‘docker commit my_container my_image’

### Docker push

`docker push` allows you to upload your image to Dockerhub.

Example: `docker push username/image_name:tag`

### Docker Prune:

Over time, Docker keeps unused containers, images, and other data. To clean up and free space, you can use Docker prune.

`docker system prune`
