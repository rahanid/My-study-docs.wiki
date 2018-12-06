### Build an image:
docker build . -t mypdtimg:0.1  (frequent)

### To run a container based on image
docker run -d -p <hostport>:<containerport> --name <containername> <imagename>

### Tag an image to a repo:
docker tag local-image:tagname reponame:tagname

### Push an image to repo:
docker push reponame:tagname

### Force delete an image:
docker rmi -f mypdtimg:1.2

### Remove a container:
Docker rm <containerid>

### Command to run an application on specific port:
docker run -p <host-port>:<container-port> <img_name>

### Command to run  a container on specific port at background with name:
docker run --name <name>-d -p <host-port>:<cont-port> <imgname>

### Command to run an application in detached mode:
docker start <container-id>

### Command to explore  container file system:
docker exec -i -t 665b4a1e17b6 /bin/bash

### To initialize docker swarm:
docker swarm init

### To run docker service using compose:
docker stack deploy -c docker-compose.yml <service-name>

### To list docker service:
docker service ls

### Lists docker service tasks:
docker service ps getstartedlab_web

### Bring down app:
docker stack rm getstartedlab

### down the swarm.
docker swarm leave --force

### up mysql image as container with password
docker run -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 --restart always -d mysql


docker stack ls                                            # List stacks or apps
docker stack deploy -c <composefile> <appname>  # Run the specified Compose file
docker service ls                 # List running services associated with an app
docker service ps <service>                  # List tasks associated with an app
docker inspect <task or container>                   # Inspect task or container
docker container ls -q                                      # List container IDs
docker stack rm <appname>                             # Tear down an application
docker swarm leave --force      # Take down a single node swarm from the manager
