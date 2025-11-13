<!---
Title: Docker
SubFolder: Libraries/Frameworks/Tools
-->

# Table of contents  

* [General](#general)
* [Docker File](#Docker_File)
* [Docker Compose](#Docker_Compose)
  * [Example of a Docker Compose File](#Example_of_a_Docker_Compose_File)
  * [Components of a Docker Compose File](#Components_of_a_Docker_Compose_File)  


--- 
<a name="general"></a>  
# General  

<a name="Docker_File"></a>  
# Docker File  

<a name="Docker_Compose"></a>  
# Docker_Compose

<a name="Example_of_a_Docker_Compose_File"></a>  
## Example of a Docker Compose File

Here's an example of a docker compose file. This is to illustrate the general structure as an example.  
This example shows 3 services: frontend, backend, and database.
```
## Example of a Docker Compose File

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
<a name="Components_of_a_Docker_Compose_File"></a>   
## Components of a Docker Compose File   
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
* volume: 
  * structure -> <volume_name>:/<container_path>
  * structure -> <host_path>:<container_path>
  * Basically volumes are persistent data, outside of containers. So if the container restarts, the data in volumes (because it is by nature, persistent) will not be erased. Think of it as detached data.
  * Whatever happens to the container, the volume will survive. So if the container exists or gets stopped manually and destroyed, the volume will continue existing and continue containing the data until modified.
  * The first structure defines a volume (by name) which is linked to a directory. This "type" of volume links an entire  directory to a volume. So when the program modifies something in that directory (database, text file, etc etc), the data will persist beyond the containers life cycle. 
  * The second structure (called bind volumes) just directly links the original directory/file on the machine to the directory/file in the container. This binds the two which means that the program running inside the container can directly modify the directory/file on the host system. For example, think of a log file. When you shut down the container, you want the log file to exist locally on your machine. Using this binding can show you in real time any modifications in a log file from inside the container to the host's local log files. 
  * The second structure (binding volumes to host) is only useful in development when you need to see updates directly. In production, this is not needed and actually not idea. The general idea is to keep the image isolated from the machine, so binding inside/outside the container is not recommended in production.
  * The container, being itself an environment, has a folder structure (linux). So when the container is running, you can access the files inside the container. This way, you can inspect the volumes if needed.
* network:
  * Docker Networks are virtual private networks (VLAN), managed by docker. 
  * Basically the "internet" system of the containers. This is what the containers use to communicate with each other when they're in the same overall container.
  * What I mean by the same overall container is that you can run all containers on the same machines under the same overall container. This means that everything is next to each other on the same machine. In deployment, this would be basically all of your images running in the same server, which is running multiple containers together. 
  * When the containers are next to each other (in the same overall container), they can communicate with each other using their service names as hostnames (instead of normal URLs). But only if they're next to each other. 
  * When they're not next to each other (so each container running in a different server, like frontend with Vercel, backend with azure websites, and database with azure database for example), the server has a hostname and a port which passes whatever request to the container (the container having its own port, normally binded to the servers port by the server itself).
  * In the docker compose file, having each service be in the same network mean that each one can communicate with each other, being under the same network.
  * options: 
    * "bridge" -> Default type. Used for multiple containers under the same docker host (the containers are next to each  other).
    * "host" -> container shares the host machines network stack. So the ports are directly bound to the host's ports. No isolation.
    * "overlay" -> One level higher than "bridge". Network of multiple docker hosts. Becomes a network of docker host nodes connected together. This always to have containers talk to each other across different machines, but within a private network managed by docker. (Swarms or distributed systems).
    * "none" -> Completely disables the network function.  
* build:
  * The section that defines any building plans for the container.  
* context:  
  * Always under build:  
  * Defines the path to the directory on the host machine where the Dockerfile and source code are.  
* dockerfile:  
  * This is an additional optional option under build:  
  * In the directory defined in the context option above, if there is no docker file explicitly name "Dockerfile", the docker runner wont be able to find the dockerfile for that image to build that image. So if the dockerfile is named something else, this option can be used to specifically point out which file is the dockerfile. However, if the docker file is named "dockerfile" you don't need this added component.
* depends_on: 
  * This allows the creation + running of the containers in a specified order. 
  * When defining another service in the depends_on section, you're telling docker to create and run that service before running this service.
  * Can do linear dependence -> all services depend on another uniquely, so it's one by one.
  * multi-level parallel dependence -> some services can depend on the same service. So once the first service is running, both lower level service can start running at the same time, if parallel execution is allowed.


