# Docker

Docker provides images that are shared to enable fast and simple and reliable setup of applications.

Docker is the means to package an operating environment, these environments are self contained and hence they are named Container. The two supported Containers types are Linux and Windows. Containers use the underlying Operating System resources and drivers, so Windows containers need to run on Windows, and Linux containers need to run on Linux. There is no exception, for example, there is a Linux Docker for Windows and Mac, it runs the Containers in a Linux Virtual Machine so the containers are still running on Linux and indirectly on the hosting Windows and Mac.

Docker is used for the packaging of applications. To reliably deploy a fully tested environment onto a machine that otherwise is not configured to support the application that is being deployed. Containers have other benefits but they are overshadowed by the reliable packaging of applications.

A Container is also an independent environment; A problem in one Container does not interfere with an application running in another Container.

A Container can have different versions of an environment running on the same host. For example, a development and production environment may share the same device, development being in one container and production being in another. Development has the newer environment. Production has the well tested older version of the environment. Integration tools manage product releases in Container images, deploying the image first to development, testing, and then production.

# Install Docker service

```sh
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce=18.03.1~ce~3-0~ubuntu
sudo systemctl status docker
sudo usermod -aG docker asburr
<reboot>
```

# Check that docker is running

Docker "run" downloads the image from Docker Hub, run it again to see it run without the downloading. 
```sh
docker info
docker run hello-world
docker run hello-world
# Search hub
docker search hello-world
# list locally installed images
docker images
docker image rm IMAGE <image>
```

# Containers

```sh
# Start a container running image(ubuntu), interactively (-i) with a console/tty (-t), use the bash shell,
docker run -it ubuntu /bin/bash
```

What containers are running and attach?
```sh
docker ps –as
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS            PORTS               NAMES               SIZE
57d07bd4d345        ubuntu              "/bin/bash"         53 seconds ago      Up 52 seconds     boring_khorana      0B (virtual 64.2MB)

docker attach 57d07bd4d345
root@57d07bd4d345:/#
```

Restart a suspended container, remove, and start a new.
```sh
# Restart
docker start <containerId>
# remove
docker container rm <containerId>
# remove all containers
docker container rm $(docker ps –a –q)
# Start a new container
docker run [options] <image> [command] [argument]
# nicely stop a container.
docker stop --time=20 container_id
# quickly stop a container
docker kill container_id
```
# Creating a new image

```sh
docker commit <container id> <image name>
```

# networking in Docker

Use "host" network to have the container use the same network as the host.
Note: use "bash" when running a console.

Docker creates three networks automatically on install: bridge, none, and host.

```sh
docker network ls
docker network inspect host
docker network inspect bridge
```

# host

"host" is the host’s network. The configuration inside the container matches the configuration outside the container.

Host is needed to connect the container to the host's network for when creating a new image by installing packages from the host's network.
```sh
# Start with the default ubuntu image.
docker run -it --net=host ubuntu /bin/bash
apt-get update
# install the networking packages.
apt-get install iputils-ping
apt-get install net-tools
# test them
ping www.google.ca
ifconfig
exit
# Create a new image.
docket commit ubuntu-network $(docker ps -l -q)
```

# bridge

"bridge" is connected to by default. Run ifconfig on the Linux host to view the bridge network.
You must connect containers with the --link option in your docker run command. It’s better to define your own networks.

For example,
```sh
docker run -it --net=bridge --name=A1 ubuntu-ping /bin/bash
$
docker run -it --net=bridge --link=A1 --name=A2 ubuntu-ping /bin/bash
$ ping A1
PING A1 (172.17.0.2) 56(84) bytes of data.
64 bytes from A1 (172.17.0.2): icmp_seq=1 ttl=64 time=0.184 ms
```

## Building a bridge network.

```sh
docker network create --driver bridge my_isolated_bridge_network
3b7e1ad19ee8bec9628b18f9f3691adecd2ea3395ec248f8fa57a2ec85aa71c1
```

# none

"None" is a local loopback interface (i.e., no external network interface).

