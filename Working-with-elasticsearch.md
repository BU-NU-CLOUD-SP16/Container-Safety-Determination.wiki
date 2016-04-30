# Elasticsearch

## Setting up elasticsearch
`ubuntu@xyz$ docker run -d -p 9200:9200 elasticsearch`

In our examples, we assume that our elasticsearch is running with ip-address 10.10.10.15. Change it accordingly as per your ip-address.

## Commands to interact with elasticsearch
List all indexes: `$ curl '10.10.10.15:9200/_cat/indices?v'`

Delete an index: `$ curl -X DELETE '10.10.10.15:9200/ubuntu:latest'`

List all the content within an index:-

    curl -XGET 'http://10.10.10.15:9200/ubuntu:latest/_search?scroll=1m&pretty=true' -d '
    {
        "query": {
                "match_all" : {}
        }
    }
    '

## Index mapping used for storing golden/reference image files
For each file, unique id is the hexdigest of filepath. For each file, we store filepath and the sdhash of the file. Below diagram lists the mapping used storing information related to a file in reference image.
* file: full path of the file
* sdhash: hash value of file
![](https://raw.githubusercontent.com/wiki/BU-NU-CLOUD-SP16/Container-Safety-Determination/images/ref_index_mappings.PNG)

## Index mapping used for storing the results of a scanned image
We store the result of an image named "xyz:12" in an index named judgeresult:xyz:12. The index consists of metadata related to all the files which seems to be changed than the original files.
* file: full path of the file wrt image
* sdhash: hash value of file
![](https://raw.githubusercontent.com/wiki/BU-NU-CLOUD-SP16/Container-Safety-Determination/images/judgeresults.PNG)

## Other links
[Elasticsearch query to list all records](http://stackoverflow.com/questions/8829468/elasticsearch-query-to-return-all-records)

## plugins for elasticsearch
```
bin/plugin install mobz/elasticsearch-head
bin/plugin install royrusso/elasticsearch-HQ
bin/plugin install lukas-vlcek/bigdesk
```

Check the plugins using these urls:-
* http://host-ip:9200/_plugin/head/
* http://host-ip:9200/_plugin/hq/
