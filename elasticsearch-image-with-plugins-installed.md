#### Using already built image
```
docker pull rahulait/elasticsearch_head_hq
docker run -d -p 9200:9200 rahulait/elasticsearch_head_hq
```
#### Building from scratch
* Start an elasticsearch docker container.
```
$ docker run -d -p 9200:9200 elasticsearch
```
* Login to the container.
```
$ docker exec -it 903609f8a52a /bin/bash
```
* Install plugins (whichever required)
```
root@903609f8a52a:/usr/share/elasticsearch# bin/plugin install mobz/elasticsearch-head
root@903609f8a52a:/usr/share/elasticsearch# bin/plugin install royrusso/elasticsearch-HQ
```
* Exit from container
```
root@903609f8a52a:/usr/share/elasticsearch# exit
```
* Commit the container as image.
```
$ docker commit 903609f8a52a elasticsearch_with_plugins
```

Now, using this new image, you can launch containers which will have the plugin installed.

[Working with Elasticsearch](https://github.com/BU-NU-CLOUD-SP16/Container-Safety-Determination/wiki/Working-with-elasticsearch)
