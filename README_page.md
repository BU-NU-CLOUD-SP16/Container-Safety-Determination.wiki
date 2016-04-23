# Container Safety Determination
*Rahul Sharma*: **[https://www.linkedin.com/in/rahulsharmaait](https://www.linkedin.com/in/rahulsharmaait)**  
*Jeremy Mwenda*: **[https://www.linkedin.com/in/jeremy-mwenda-7868a12a](https://www.linkedin.com/in/jeremy-mwenda-7868a12a)**  
*Renqing Gao*: **[https://www.linkedin.com/in/gladiusgao/en](https://www.linkedin.com/in/gladiusgao/en)**  
*Kostas Papadopoulos*: **[www.linkedin.com/in/kwstaspapadopoulos](www.linkedin.com/in/kwstaspapadopoulos)**  
  
**Mentored by**: *Sastry S. Dury  (IBM Research)*
   
  
  

Container-Safety-Determination(CSD) provides a scalable tool aimed to help classify the safety of the code that runs in containers. CSD scans an image and compares all its files with a reference database of known malicious and non-malicious binaries in order to determine the safety-state of the container. 

---------
#### Design:
***Crawl --> Pull --> Hash --> Compare***
    
CSD works by crawling an assigned Docker registry. Whenever someone pushes a new image, CSD pulls that image and proceeds to compute the hash of all its files. CSD utilizes **[sdhash](https://github.com/sdhash/sdhash)** to compare the binaries of each file to an **[elasticsearch](https://github.com/elastic/elasticsearch)** database, containing the hashes of all the reference image files. The files that are not found in the database or are deemed to be different from the reference, can then be sent to external scanning tools for further analysis. We have currently integrated ClamAV as an external scanner for such files. 
    
The end-goal of the CSD design is to provide a customizable and scalable way for engineers to check safety-related attributes of suspicious image files in order to help them decide the safety status of an image.

