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
