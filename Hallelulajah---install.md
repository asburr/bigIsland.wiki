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
```sh
docker info
```

