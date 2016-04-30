#### Clone the repository
```
bash$ sudo su
bash# git clone https://github.com/BU-NU-CLOUD-SP16/Container-Safety-Determination.git /opt/csd
bash# cd /opt/csd
csd# git checkout containers
```
#### Running docker-registry
```
csd# cd /opt/csd/registry
registry# vi config.yml   <---- Set the endpoint's URL to local-ip
registry# /bin/bash install_registry.sh <local-ip> 5000
# Provide some username and password when asked for to set.
registry# docker login <local-ip>:5000
```
#### Setting up elasticsearch
```
registry# docker run -d -p 9200:9200 rahulait/elasticsearch_head_hq
```
#### Running the code in container
```
registry# cd /opt/csd
csd# cp /opt/csd/endpoint/settings_template.ini /opt/csd/endpoint/settings.ini
csd# vi /opt/csd/endpoint/settings.ini  <----- set registry username and password
csd# vi /opt/csd/scripts/esCfg.py       <----- set ip-address of elasticsearch

csd# docker pull rahulait/container_safety_determination

csd# docker run -it -p 9999:9999 -v /var/run/docker.sock:/var/run/docker.sock -v /etc/docker:/etc/docker -v /opt/csd:/opt/csd rahulait/container_safety_determination /bin/bash start_services.sh
```
#### Committing first image with unknown files
```
bash$ docker run -it -v /home/ubuntu/tmp:/ttt ubuntu:14.04 /bin/bash
root@836cf4283b27:/# cp /bin/ps /bin/netstat
root@836cf4283b27:/# cp /bin/cat /bin/ps

# PRESS CTRL-P CTRL-Q
# Get the docker-id and commit it

bash$ docker commit 836cf4283b27 <local-ip>:5000/malicious
bash$ docker push <local-ip>:5000/malicious
```
#### See status on Elasticsearch
```
http://<local-ip>:9200/_plugin/head
```
