Before setup, <br> 
1) Check the software details mentioned in [**Configuration**](https://github.com/dbpedia/linking/wiki/Configuration). Make sure the docker is installed and running. <br>
2) There are three components available
  * [Ontoconnect - UI](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-ui-docker-setup)
  * [Ontoconnect - BATCH](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-batch-docker-setup)
  * [Ontoconnect - OAEI](https://github.com/dbpedia/linking/wiki/OntoConnect-Docker-SetUP#ontoconnect-oaei-docker-setup)

### OntoConnect-UI-Docker Setup
***
1) Download the following files from the [dbpedia/linking](https://github.com/dbpedia/linking).
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbuilt.sh
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerweb.sh
2) Change your current directory to the directory where script files are downloaded.
3) Now execute the below command in terminal/command prompt
   * To start the project
   ```
   ./ontodockerbuilt.sh prod start
   ```
   * To stop the project
   ```
   ./ontodockerbuilt.sh prod stop
   ```
   * To delete the project
   ```
   ./ontodockerbuilt.sh prod del
   ```

### OntoConnect-BATCH-Docker Setup
***
1) Download the following files from the [dbpedia/linking](https://github.com/dbpedia/linking).
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbuilt.sh
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbatch.sh
2) Change your current directory to the directory where script files are downloaded.
3) Now execute the below command in terminal/command prompt
   * To start the project
   ```
   ./ontodockerbuilt.sh prod start
   ```
   * To stop the project
   ```
   ./ontodockerbuilt.sh prod stop
   ```
   * To delete the project
   ```
   ./ontodockerbuilt.sh prod del
   ```

### OntoConnect-OAEI-Docker Setup
***
1) Download the following files from the [dbpedia/linking](https://github.com/dbpedia/linking).
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockerbuilt.sh
   * https://github.com/dbpedia/linking/blob/master/dockerhub/ontodockeroaei.sh
2) Change your current directory to the directory where script files are downloaded.
3) Now execute the below command in terminal/command prompt
   * To start the project
   ```
   ./ontodockerbuilt.sh prod start
   ```
   * To stop the project
   ```
   ./ontodockerbuilt.sh prod stop
   ```
   * To delete the project
   ```
   ./ontodockerbuilt.sh prod del
   ```
