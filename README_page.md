# Container Safety Determination

Container-Safety-Determination(CSD) provides a scalable tool aimed to help classify the safety of the code that runs in containers. CSD scans an image and compares all its files with a reference database of known malicious and non-malicious binaries in order to determine the safety-state of the container. 

---------
#### Design:
***Crawl --> Pull --> Hash --> Compare***
    
CSD works by crawling an assigned Docker registry. Whenever someone pushes a new image, CSD pulls that image and proceeds to compute the hash of all its files. CSD utilizes **[sdhash](https://github.com/sdhash/sdhash)** to compare the binaries of each file to an **[elasticsearch](https://github.com/elastic/elasticsearch)** database, containing the hashes of all the reference image files. The files that are not found in the database or are deemed to be different from the reference, are then sent to 

