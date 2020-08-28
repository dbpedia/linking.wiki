Before setup, <br> 
1)Check the software details mentioned in [**Configuration**](https://github.com/dbpedia/linking/wiki/Configuration). Make sure the docker is installed. <br>
2)Then, download two pre-trained models from [**Model**](https://github.com/dbpedia/linking/wiki/Model). Download correct models based on which dataset you are working on. <br>
3)Clone the [dbpedia/linking](https://github.com/dbpedia/linking) to a local system. <br>
  * Create a folder (Say "OntoConn").
  * Change your current directory to "OntoConn".
```
cd OntoConn
```
  * Clone the git repository. It should create a folder named "linking" and all the files should be downloaded into the "linking" folder.
```
git clone https://github.com/dbpedia/linking.git
```
  * Change your current directory to "linking".
```
cd linking
```
***

### 1) Script Setup
* This is the easiest way to set up the entire code(UI, Java, Python).
* For this, we need [Docker](https://github.com/dbpedia/linking/wiki/Configuration#installation-tool) software tool.
* First step is to clone the [dbpedia/linking](https://github.com/dbpedia/linking) to a local system.
* First download two pre-trained models. 
  * The first one is pre-trained (FastText model-English: bin+text, text-wiki.en.bin)[https://fasttext.cc/docs/en/pretrained-vectors.html] 
  * The second one is OntoConnect-Model. We will update models for different datasets.
    * For [Anatomy Dataset](http://oaei.ontologymatching.org/2019/anatomy/index.html), download the model from [GitLink](https://github.com/dbpedia/linking/tree/master/tmp_model/anatomy) ~ model_300_mean_anatomy.pt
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
       _(Then it will ask )_
     ```
       **Do you want to build[Y/N] ?**
     ```
       _(If you want to build from scratch then write Y/y or write N/n)_
       _(Then it will ask )_
       ```
       **Do you want to copy FastText pre-trained model[Y/N]**
       ```
       _(If you want to copy the fasttext model to docker image then write y otherwise n. For the first time it should be y)_
       _(Then it will ask )_
       ```
       **Please Enter FastText pretrained model**
       ```
       _(Here copy the entire path of downloaded fasttext wiki.en.bin. e.g. /Users/abc/fasttext/wiki.en.bin_
_)_
       _(Then it will ask )_
       ```
       **Do you want to copy OntoModel pretrained model[Y/N]**
       ```
       _(If you want to copy the onto-connect model to docker image then write y otherwise n. For the first time it should be y)_
       _(Then it will ask )_
       ```
       ** Please Enter OntoModel pretrained model**
       ```
       _(Here copy the entire path of downloaded onto-connect model. e.g. /Users/abc/onto-model/model_300_mean_final.pt)_

Now it will download and configure all the necessary files and packages by itself.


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
docker run -d -p 5000:5000 ontosim-py:v1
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
