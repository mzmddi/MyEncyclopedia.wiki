<!---
Title: Docker
SubFolder: Libraries/Frameworks/Tools
-->

### Table of contents  

* [General](###General)
* [Docker File](###DockerFile)
* [Docker Compose](###DockerCompose)
  * [Example of a Docker Compose File](####ExampleofaDockerComposeFile)
  * [Components of a Docker Compose File](####ComponentsofaDockerComposeFile)

--- 
### General

### Docker File

### Docker Compose

#### Example of a Docker Compose File

Here's an example of a docker compose file. This is to illustrate the general structure as an example.  
This example shows 3 services: frontend, backend, and database.
```
# Example of a Docker Compose File
version: "3.9"

services:

  db:
    image: <image-name>
    container_name: <container_name>
    restart: <"always", "on-failure", "unless-stopped", "no">
    environment:
      <ENV_KEY_1>: <value_1>
      <ENV_KEY_2>: <value_2>
      <ENV_KEY_3>: <value_3>
    ports:
      - "<host_port>:<container_port>"
    volumes:
      - <volume_name>:/<container_path>
      - <host_path>:<container_path> 
    networks:
      - <network_name>

  backend:
    build:  
      context: <path_to_backend_folder>
      dockerfile: <Dockerfile_name>
    container_name: <container_name>
    restart: <"always", "on-failure", "unless-stopped", "no">
    ports: 
      - "<host_port>:<container_port>"
    environment:
      - <ENV_KEY>=<value>
      - <ENV_KEY>=<value>
    depends_on:
      - <db_service_name>
    networks:
      - <network_name>

  frontend:
    build:
      context: <path_to_frontend_folder>
      dockerfile: <Dockerfile_name>
    container_name: <container_name>
    restart: <"always", "on-failure", "unless-stopped", "no">
    ports:
      - "<host_port>:<container_port>"
    depends_on:
      - <backend_service_name>
    networks:
      - <network_name>

volumes:
  <volume_name>:

networks:
  <network_name>:
    driver: <"bridge", "overlay", "host", "none">
```

#### Components of a Docker Compose File  
Here's a simple list of components within a docker compose file and a brief explanation and/or some notes.  
* restart: 
  * Basically the configuration option of when and if to restart the container should the container fail and shut  down. 
  * options: <"always", "on-failure", "unless-stopped", "no">
    * "always" -> Always restart the container regardless of why it shut down. Includes a manual shut down too.
    * "on-failure" -> Restarts the container if the container shut down with an error in the exit. Does not include manual shut down.  
    * "unless-stopped" -> Restarts regardless of exit with error or not. However, does not include manual shut down.
    * "no" -> Does not restart. Never restarts basically. 
* environment:
  * All the environment variables injected in the container to be used by the running image.
  * Can be defined here in the docker compose file, or in an env file and then injected in the container. 
* ports: 
  * structure -> "<host_port>:<container_port>"  
  * Since docker is basically a closed environment running on a machine, the internal port defined in the program corresponds to the port of the docker container. Think of it as an added level of abstraction whereas without docker, it's just program -> machine, but with docker it is now program (image) -> container -> machine. 
  * This option links or binds the port of your machine (host_port) to the container port (container_port). And so, if needed to access the container from outside (like db access or api requests), the outside port needs to be the machine's (host's) port, then it gets transfered to the container's port, which is what the image uses.
  * Keep in mind that this might be the reason why the port needed to access the program might not be the same port defined in the code (because of the binding).



