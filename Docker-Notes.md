## Docker Config files:

### Dockerfile: 
Purpose: how to build a container.  
Key commands:
* FROM: base image to build the container from
* RUN: commands to run inside the image in order to modify it in someway
* ADD: copy files from host inside the container
* CMD: used once in the file to launch the desired resulting app

### docker-compose.yaml:
Purpose: how to build a more complex app by “connecting” several containers.  
Key fields:
* version: defines the version of compose to use.  Not just decoration; changes behaviour
* services: parent tage of list of all containers which will run
* build: if the container needs to be built; points to dockerfile directory and other options
* command: same as CMD for the container above; keep here only if using compose
* volumes: list volumes to be used; array possible; global “/” definition possible
* ports: HOST:CONTAINER ports defined for container’s app; array possible
* image: needed if build isn’t required
* networks: define network(s) to communicate between containers.; array possible; global “/” definition possible
* environment: sets ENV variables in the container; array possible


### docker-stack.yml:
Purpose: to be used with with swarm in order to deploy.  Adds one field, deploy, with several subfields to the docker-compose.yml file.  Can be used instead of docker-compose (docker stack).  Not to be used without swarm.  Allows scaling.  
Key field other than those for docker-compose:  
* deploy:
* Replicas: number of instances for service (container)
* Restart policy: when and why to restart container


