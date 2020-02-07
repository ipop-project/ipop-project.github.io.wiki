These are the steps to run IPOP inside a Docker container, from an image available on DockerHub. This has been tested on Ubuntu 18.04 and 18.10

## Install dependences:

The major dependences are Open vSwitch and Docker installed. The following commands have been tested on Ubuntu 18.10 - your mileage may vary:

```
apt-get update -y 
apt-get install -y openvswitch-switch \
                        python3.6 python3-pip python3-venv \
                        apt-transport-https \
                        ca-certificates \
                        curl git \
                        software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository \"deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable\" 
apt-cache policy docker-ce 
apt-get install -y containerd.io=1.2.6-3 \
                       docker-ce-cli=5:18.09.7~3-0~ubuntu-bionic \
                       docker-ce=5:18.09.7~3-0~ubuntu-bionic 
groupadd -f docker
usermod -a -G docker $USER
```

## Create a Docker network namespace

docker network create dkrnet
   
## Create network folders on host for configuration and logs

The example below will assume you have the following folders created:

```
/home/user/ipop/config
/home/user/ipop/log/drk001
```  
And that a valid IPOP configuration file is stored in:

```
/home/user/ipop/config/config-001.json
```

## Run the container

```
docker run -d -v /home/user/ipop/config/config-001.json:/etc/opt/ipop-vpn/config.json -v /home/user/ipop/log/drk001:/var/log/ipop-vpn/ -v --rm --privileged --name ipop-dkr001 --network dkrnet ipopproject/ipop-vpn:1.0 /sbin/init
```    
 
You should then be able to log in to the container and check it obtained an IPOP virtual network address:

