# Docker

Docker is another virtual environment, who needs another VM? Docker provides the ability to run the Linux and Windows and MaxOS environment on Linux and Windows devices. Docker provides the configuration tools to re-create the same environment on different environments. Docker provides containers, each being separate environments in which one or more applications can run independently on the same device. Images of the docker containers are shared to enable fast and simple setup of systems. Development and production share the same device, development being in one container and production being in another. Containers can have different versions of an environment, development can have the newer version while production has the stable version. Integration tools manage product releases in Docker images, deploying the image first to development, then testing, and then production.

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

