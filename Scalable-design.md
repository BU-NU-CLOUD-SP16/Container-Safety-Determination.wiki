# Scalable Design

## Scaling using Containers
* TODO -- @rahulait

## Performance improvements using multi-threading
Our image scanning process involves pulling an image from docker registry, calculating sdhash for each file in the image, and indexing or doing lookup of sdhash in elasticsearch. Since there can be a lot of files in an image, we can speed up image scan by running multiple parallel threads to calculate sdhashes and index or lookup. Our threading design is as follows:
#### Main thread:
* Pull image from docker registry
* Get a list of paths for all files in the image and add these paths to an internal python queue (**queue1**)

#### Processor threads:

We run two threads for calculating sdhashes of files in an image. Each of the threads continuously fetches a file path from **queue1**, calculates the sdhash of the file specified by the file path, and puts the sdhash into an internal queue (**queue2**).

#### Index/Lookup threads:
We have two threads for indexing or doing lookups of sdhashes in elasticsearch. Each thread fetches sdhashes from **queue2**, and indexes or does lookup.

[[https://github.com/BU-NU-CLOUD-SP16/Container-Code-Classification/blob/master/images/threading.png]]

Using this threading design, we were able to reduce the time it takes to index an ubuntu image from 114 seconds down to 63 seconds.