`$ uname -r    #requires version 3.10 or higher`

`$ sudo apt-get update`

`$ sudo apt-get install apt-transport-https ca-certificates`

Add the new GPG key. This commands downloads the key with the ID 58118E89F3A912897C070ADBF76221572C52609D from the keyserver hkp://ha.pool.sks-keyservers.net:80 and adds it to the adv keychain. For more info, see the output of man apt-key.

`$ sudo apt-key adv \
               --keyserver hkp://ha.pool.sks-keyservers.net:80 \
               --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`

`$ echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list`

`$ sudo apt-get update`

Verify that APT is pulling from the right repository

`$ apt-cache policy docker-engine`

For Ubuntu Trusty, Wily, and Xenial, install the linux-image-extra-* kernel packages, which allows you use the aufs storage driver.

`$ sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual`

`$ sudo apt-get update`

`$ sudo apt-get install docker-engine`

`$ sudo service docker start`

`$ sudo docker run hello-world`

Create the docker group.

    $ sudo groupadd docker

Add your user to the docker group.

    $ sudo usermod -aG docker $USER


To list all running and stopped containers

`docker ps -a`

To list all running containers (just stating the obvious and also example use of -f filtering option)

`docker ps -a -f status=running`

To list all running and stopped containers, showing only their container id

`docker ps -aq`

To remove all containers that are NOT running

    docker rm `docker ps -aq -f status=exited`
