#### Detach from a container
`CTRL-p CTRL-q`

#### Remove all containers which are not running/killed
`docker rm $(docker ps -aq)`

#### Modifying MTU for docker containers
https://rahulait.wordpress.com/2016/02/28/modifying-default-mtu-for-docker-containers/

#### Attach to a running container
`docker exec -it <container-id> /bin/bash`

#### Creating a link between containers
This adds an entry of ip-address of one machine to the /etc/hosts file of the other machine.
```
docker run -d --name database postgres
docker run -d -P --name website --link database:db nginx
```