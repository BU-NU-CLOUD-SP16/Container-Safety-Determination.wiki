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

[Elasticsearch query to list all records](http://stackoverflow.com/questions/8829468/elasticsearch-query-to-return-all-records)