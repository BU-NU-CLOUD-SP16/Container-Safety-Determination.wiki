#### Repo link:
    https://github.com/gladius1218/not-dockers-ui
#### Dependent packages:
    flask: pip install flask
    flask-CORS: pip install -U flask-cors

#### How to start DockerUI:
**start endpoint**

**start elasticsearch API**

**start DockerUI**

    cd <dir_to_dockerui>/not-dockers-ui/
    npm install
    npm install -g grunt-cli
    # Make sure your Docker daemon is running
    grunt run     # Takes a while, will build the image locally as dockerui:latest and run it on port 9000

    # Run dockerui on specified port XXXX
    docker run -d -p XXXX:9000 --privileged -v /var/run/docker.sock:/var/run/docker.sock dockerui
    
    In case of any errors related to '/usr/bin/env: node: No such file or directory', run this command:
    sudo ln -s /usr/bin/nodejs /usr/bin/node

#### API & Port used:
    Container scan API: host:9999/scan/<container_id>
    Elasticsearch API: host:9002/get_judge_res/<image>

#### Modified files:
**components/startContainer/startContainerController.js:**

**components/containers/containersController.js:**