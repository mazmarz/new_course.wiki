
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

#### Volume notes:

Volumes can be named or unnamed.  To create an unamed volume, simply don't specify the name but only the mount point: 

  volumes:                                                                                                                                                                                    
     - php:/var/html/htdocs   
as opposed to:

  volumes:                                                                                                                                                                                    
     - :/var/html/htdocs   
note if you pass it a local directory you get a bind for your volume to a local directory:

  volumes:
     - /opt/docker/lib:/var/html/htdocs

On the command line either the -v or the --mount flags are used. --mount takes source=$source,targe=$target key pairs while
-v takes $source:$target arguments

docker volume ls/create/inspect

#### Network notes:

The basic network is a Linux bridged network.  If no network is defined, the default network is used, however, discover (dns) isn't active on the default network. 
Unlike volumes, networks need to be already created to attach a container to it: --network=$network_name.  With docker network create one should use the --subnet argument to specify the network one wants to use.

