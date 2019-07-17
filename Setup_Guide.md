We have two types Setup.<br>
1) Script Setup <br>
2) Docker Setup <br>
3) Source Code Setup <br>

Before setup check the software details mentioned in [Configuration](https://github.com/dbpedia/linking/wiki/Configuration)

***

### 1) Script Setup
* This is the easiest way to set up the entire code(UI, Java, Python).
* For this, we need [Docker](https://github.com/dbpedia/linking/wiki/Configuration#installation-tool) software tool.
* First step is to clone the [dbpedia/linking](https://github.com/dbpedia/linking) to a local system.
* There should be a bash script file named "ontobuilt.sh".
* Give permission to the script.
```
chmod +x ontobuilt.sh
```
* The following is the command format 
```
./ontobuilt.sh <environment> <activity>
```
* The &lt;environment&gt; can be following
   * dev --> This is for development, it will execute "docker-compose-dev.yml".
   * test --> This is for test, it will execute "docker-compose-test.yml".
   * prod --> This is for production, it will execute "docker-compose-prod.yml".

* The &lt;activity&gt; can be following
   * start --> This will build the entire project in the docker container.
   * stop --> This will remove the project from the docker container".
   * del --> This will remove the built images from the docker container permanently.

* If you have cloned the git repository and working on the same folder structure then use the following commands.
   * Build and deploy in the docker container.
     ```
       ./ontobuilt.sh prod start
     ```
   * Stop images in the docker container.
     ```
       ./ontobuilt.sh prod stop
     ```
   * Remove images in the docker container.
     ```
       ./ontobuilt.sh prod del
     ```

* To check if every service is running
   * For Python WebService, use this link. If python web service is up and running then it will show the message **"Ontosim : python web service is working!"**
    ```
      http://localhost:5000/OntoSimPyMain/ontorestservice/ontopy/testtask
    ```
   * For Java WebService, use this link. If java web service is up and running then it will show the message **"Ontosim : java web service is working!"**
    ```
      http://localhost:8080/OntoSimilarity/ontorestservice/ontojava/testtask
    ```     
   * For UI, use this link. If UI is up and running then it will show render the **OntoSimilarity home page**.
    ```
      http://localhost:80
    ```

***

### 2) Docker Setup
In Docker Code Setup, there are mainly three parts(UI, Java, Python). There is individual Dockerfile for each part.
### 2.1) UI Docker part setup
* First go to the respective folder, "/linking_ui/OntoSimUI/".
* Then run these two commands.
```
docker build -f Dockerfile -t ontosim-ui:v1 .
docker run -d -p 80:80 ontosim-ui:v1
``` 
### 2.2) Java Docker part setup
* First go to the respective folder, "/linking_java/".
* Then run these two commands.
```
docker build -f Dockerfile -t ontosim-java:v1 .
docker run -d -p 8080:8080 ontosim-java:v1
```
### 2.3) Python Docker part setup
* First go to the respective folder, "/linking_py/".
* Then run these two commands.
```
docker build -f Dockerfile -t ontosim-py:v1 .
docker run -d -p 5000:500- ontosim-py:v1
```

* To check if every service is running
   * For Python WebService, use this link. If python web service is up and running then it will show the message **"Ontosim : python web service is working!"**
    ```
      http://localhost:5000/OntoSimPyMain/ontorestservice/ontopy/testtask
    ```
   * For Java WebService, use this link. If java web service is up and running then it will show the message **"Ontosim : java web service is working!"**
    ```
      http://localhost:8080/OntoSimilarity/ontorestservice/ontojava/testtask
    ```     
   * For UI, use this link. If UI is up and running then it will show render the **OntoSimilarity home page**.
    ```
      http://localhost:80
    ```
***

### 3) Source Code Setup
In Source Code Setup, there are mainly three parts.
### 3.1) UI Source part setup

### 3.2) Java Source part setup

### 3.3) Python Source part setup
