## Running docker-registry with TLS enabled
```
# Clone the project
git clone https://github.com/BU-NU-CLOUD-SP16/Container-Code-Classification.git ccc

# Change to registry directory
cd ccc/registry

# Modify config.yml and change url to current machine's ip-address
vi config.yml

# Install docker-registry
# NOTE: when prompted, provide username and password that you want to use to login to docker-registry.
sudo /bin/bash install_registry.sh <local-ip> 5000

# Login to docker registry
docker login <local-ip>:5000
```
## Setting up elasticsearch
```
docker run -d -p 9200:9200 rahulait/elasticsearch_head_hq
```
## Running the code in a container
```
# change to build directory
cd ccc/build

# build the image
docker build -t containerscan .

# Once its done, you will have a new image named containerscan in your images

# Launch a container from it
docker run -d -p 9999:9999 -v /var/run/docker.sock:/var/run/docker.sock -v /etc/docker:/etc/docker containerscan

# Login to docker-registry from within the container
docker exec -it <container-id> bash -c 'docker login --username=<username> --password=<password> --email=<email> <host>:5000'

# Example:
docker exec -it 00e5277e1df5 bash -c 'docker login --username=myproject --password=Pass123 --email=test@test.com 10.10.10.10:5000'
```