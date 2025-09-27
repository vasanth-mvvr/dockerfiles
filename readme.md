# **Docker installation and commands**
```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
# **Starting docker and enabling the service**
```
systemctl start docker
systemctl enable docker
systemctl status docker
```
* There are two ways to run the docker commands it is in group user or root user during the docker installation there will be a group created .
```
sudo usermod -aG docker <user name ec2-user>
```
# **Docker images** 
* The docker image firsts checks in the local repo with in the container engine if it is not there it will pull from the docker hub which is a central repo.
```
docker images
```
# **Docker running can be two types**
* Type 1 pull the docker image create container and start.
```
docker pull <image name>
docker create <container id>
docker start <container id>
docker stop <container id>
```
* Type 2 is using docker run = docker pull + docker create + docker run
```
docker run <image name>
```
# **To check process state**
```
docker ps -a
```
# **To remove docker image **
* single removal entry
```
docker rmi -f <image name>
```
* Multiple removals.
```
docker rmi ` docker images -a -q`
```
# **To remove docker container **
* single removal entry
```
docker rm -f <container id>
```
* Multiple removals.
```
docker rmi ` docker ps -a -q`
```
# **To run docker in a port**
```
docker run -d -p <host id>:<container id> <image name>    # -d --> detach which runs on background
```
Note : Example --> docker run -b -p 8000:80 nginx


# ** Terminal access on running container **
* It is used to enter into the running container
```
docker exec -it <container id> bash    
```
# ** To inspect everything **
```
docker inspect <container id/ image id>
```
# **To delete cache memory**
```
docker system prune -y
```
# **To check the logs**
```
docker -f logs <name>
```
# **To build the image **
```
docker build -t url/username/image-name:tag .
```
Note : -t --> tagging
* Retagging 
```
docker tag <old name> <new name>
```


# **Docker push**
* first login in the instance
```
docker login 
docker push <username/image:tag>
```
# **Docker pull**
```
docker pull <username/image:tag>
```


* In building of the own image the following should be followed
FROM
----
from should be first instruction to represent base os
FROM image-name:tag

RUN
----
We will run instruction to install os and package and configure them . run will execute during the image creation.

CMD
----
CMD will run at the time of container creation.

ENV
----
ENV variables can be accessed and used within the container

# copy and add both are used to copy the files from workspace to docker image. but add have two advantages
1.It can directly download content form internet to file.
2.It can directly untar the files into images.

# **To get full information**
```
docker ps -a --no-trunc     
```