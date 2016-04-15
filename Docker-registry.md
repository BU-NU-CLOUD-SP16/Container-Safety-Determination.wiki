## Running docker-registry on same host where code is running
`docker run -d -p 5000:5000 --name registry registry:2`

## Running docker-registry with endpoint configured
* Create a config.yml file and add this content. Put the endpoint-ip as your VM's ip-address (or where your endpoint will be running).
```
version: 0.1
log:
  fields:
    service: registry
storage:
    cache:
        layerinfo: inmemory
    filesystem:
        rootdirectory: /var/lib/registry
http:
    addr: :5000
notifications:
    endpoints:
        - name: alistener
          url: http://<endpoint-ip>:<endpoint-port>/<URL to hit>
          headers:
            Authorization: [Bearer ]
          timeout: 500ms
          threshold: 5
          backoff: 1s
```

Example for url could be `url: http://10.10.10.21:9999/test`

* Create docker-compose.yaml file and add the below mentioned content to it.
```
registry:
  restart: always
  image: registry:2.3
  ports:
    - 5000:5000
  volumes:
    - ./config.yml:/etc/docker/registry/config.yml
```

* Start the registry by executing `docker-compose up`. To run in background, you can do `docker-compose up -d`

## Script to do the above automatically
[script to run docker-registry with endpoint configured on localhost](https://github.com/BU-NU-CLOUD-SP16/Container-Code-Classification/blob/master/registry/registry_localhost.sh)

## Run docker-registry over the network
To run docker-registry on separate server and access it, you need to setup SSL/TLS for it.

Use [this](https://github.com/BU-NU-CLOUD-SP16/Container-Code-Classification/blob/master/registry/install_registry.sh) script to setup docker registry using SSL for you.

Next, you need to place the ca.crt at `/etc/docker/certs.d/<registry-ip>:<registry-port>/ca.crt`.

For example, if your docker registry is running on 10.10.10.11:5000, then the path would be `/etc/docker/certs.d/10.10.10.11:5000/ca.crt`

## Logging in to docker registry
```
$ docker login 10.10.10.11:5000
Username: user1
Password: 
Email: test@test.com
```

## Kill and remove docker-registry
`docker stop registry && docker rm -v registry`