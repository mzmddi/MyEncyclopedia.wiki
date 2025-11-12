<!---
Title: Docker
SubFolder: Libraries/Frameworks/Tools
-->

### Table of contents  

* [General](###General)
* [Docker File](###DockerFile)
* [Docker Compose](###DockerCompose)
  * [Example of a Docker Compose File](####ExampleofaDockerComposeFile)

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
