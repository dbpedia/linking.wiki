Before setup, <br> 
1) Check the software details mentioned in [**Configuration**](https://github.com/dbpedia/linking/wiki/Configuration). Make sure the docker is installed and running. <br>
2) There are three components available
  * [Ontoconnect - UI](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-ui-docker-setup)
  * [Ontoconnect - BATCH](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-batch-docker-setup)
  * [Ontoconnect - OAEI](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-oaei-docker-setup)

### OntoConnect-UI-Docker Setup
***
1) [OntoConnect UI From DockerHub - Video demonstration Link](https://www.youtube.com/watch?v=KxCO70_l1Rc)
2) Download the following files from the [dbpedia/linking](https://github.com/dbpedia/linking).
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbuilt.sh
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerweb.sh
3) Change your current directory to the directory where script files are downloaded. Give proper permission to these script files.
   ```
   chmod 777 ontodockerbuilt.sh
   ```
   ```
   chmod 777 ontodockerweb.sh
   ```
4) Now execute the below command in terminal/command prompt
   * To start the project
   ```
   ./ontodockerbuilt.sh prod start
   ```
   ```
   --> What you want to run [WEB/BATCH/OAEI]?
   ```
   _(Type "web" )_ <br>
   _( Now open browser (eg: Firefox, Chrome), and go to **http://localhost:8080/OntoSimilarity/** )_ <br>
   _( Browse and Upload the source and target owl files )_<br> 
   <img src="https://github.com/dbpedia/linking/blob/master/diagrams/OnConn_Home.png" height="200" width="700"> <br> 
   _( The output alignment file will be generated )_<br> 
   <img src="https://github.com/dbpedia/linking/blob/master/diagrams/OntoConn_Result.png" height="200" width="700">
   * To stop the project
   ```
   ./ontodockerbuilt.sh prod stop
   ```
   ```
   --> What you want to run [WEB/BATCH/OAEI]?
   ```
   _(Type "web" )_ <br>
   * To delete the project
   ```
   ./ontodockerbuilt.sh prod del
   ```
   ```
   --> What you want to run [WEB/BATCH/OAEI]?
   ```
   _(Type "web" )_ <br>

### OntoConnect-BATCH-Docker Setup
***
1) [OntoConnect Batch From DockerHub - Video demonstration Link](https://www.youtube.com/watch?v=bxt_i7O6kic)
2) Download the following files from the [dbpedia/linking](https://github.com/dbpedia/linking).
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbuilt.sh
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbatch.sh
3) Change your current directory to the directory where script files are downloaded.
  ```
   chmod 777 ontodockerbuilt.sh
   ```
   ```
   chmod 777 ontodockerbatch.sh
   ```
4) Now execute the below command in terminal/command prompt
   * To **start** the project
   ```
   ./ontodockerbuilt.sh prod start
   ```
      ```
      --> What you want to run [WEB/BATCH/OAEI]?
      ```
      _(Type "batch" )_ <br>
      ```
      ------> Please Enter Source & Target OWL file path
      ```
      _(Type the **full path**.)_ <br>
      _(Copy the **input files (source & target files)** into this path. For example, "human.owl" and "mouse.owl" for "Anatomy")_ <br>
      _(This path should contain both the input files (source & target files) and the output alignment file would be generated in the same path.)_ <br>
      _(This path should only contain **forward-slash (/)**. For windows user, please change the slashes in the path. Do not append any slash at the end of the path. )_ <br>
      _(Example:- /Users/xyz/project/OntoConnect/input  )_
      ```
      ------> Please Enter Source OWL file name
      ```
      _(Type only the **source file name** only. For example, "human.owl" for "Anatomy")_
      ```
      ------> Please Enter Target OWL file name
      ```
      _(Type only the **target file name** only. For example, "mouse.owl" for "Anatomy")_ <br>
      _(Output file should be generated with the current time format (yyyy_MM_dd_HH_mm_ss)  )_
   * To **stop** the project
   ```
   ./ontodockerbuilt.sh prod stop
   ```
   ```
   --> What you want to run [WEB/BATCH/OAEI]?
   ```
   _(Type "batch" )_ <br>
   * To **delete** the project
   ```
   ./ontodockerbuilt.sh prod del
   ```
   ```
   --> What you want to run [WEB/BATCH/OAEI]?
   ```
   _(Type "batch" )_ <br>

### OntoConnect-OAEI-Docker Setup
***
1) It is not possible to run the OntoConnect-OAEI-Docker in the local system.