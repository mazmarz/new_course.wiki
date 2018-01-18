
### docker-compose.yaml:
Purpose: how to build a more complex app by “connecting” several containers.  
Key fields:

#### Global
* version: defines the version of composing to use.  Not just decoration; changes behavior; placed at the beginning of the file
* volumes: list volumes to be used; array possible; global “/” definition possible
* services: parent tag listing all containers which will run.  Container name will default be the service name and directory, combined.
* networks: define network(s) to communicate between containers.; array possible; global “/” definition possible

#### Service
* container_name: If you want to chose a specific name (see above)
* build: if the container needs to be built; points to dockerfile directory and other options
* command: same as CMD for the container above; keep here only if using compose
* volumes: list volumes to be used; array possible; global “/” definition possible
* ports: HOST:CONTAINER ports defined for container’s app; array possible
* image: needed if build isn’t required
* networks: define network(s) to communicate between containers.; array possible; global “/” definition possible
* environment: sets ENV variables in the container; array possible
* depends_on: ensure run sequence if there is a dependency between them

