## Run elasticsearch and expose port 9200
docker run -d -p 9200:9200 rahulait/elasticsearch_head_hq

## Running docker-registry on the localhost system exposing port 5000
docker run -d -p 5000:5000 --restart=always --name registry registry:2

## Running docker-registry on remote system with TLS configured
Use this script on the server where you want to run the registry. Copy the cert to the machines from where you want to connect to the docker-registry.

[Link to script](https://github.com/BU-NU-CLOUD-SP16/Container-Safety-Determination/blob/master/registry)

## Installing sdhash on ubuntu
Run [this script](https://github.com/BU-NU-CLOUD-SP16/Container-Safety-Determination/blob/master/scripts/install_sdhash.sh) on the machine where you want to install sdhash. It will take 10-15 mins to generate the binaries and install it, so be patient. Fix the dependency issues if any prompted by the script.
