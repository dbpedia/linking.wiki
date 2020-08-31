## OntoConnect-UI Setup
   * [OntoConnect UI From Source Code - Video demonstration Link](https://www.youtube.com/watch?v=pxEE2Jyqkgg)

***
* First, make sure you are in the "linking" folder. There should be a bash script file named "ontobuilt.sh". <br>
* Second, make sure you are executing the below instructions as the **root user** or as **administrator**.<br>
* Third, make sure before executing the following instructions, the docker should be started in your local machine.<br>
  * pull the ubuntu 18:04 by below command
    ```
    docker pull ubuntu:18.04
    ```
## OntoConnect UI START
### 1) If you are running the UI for the **first time**.
```
./ontobuilt.sh prod start
```
_(For windows user, >> ontobuilt.sh prod start )_ <br>
_(Then it will ask )_
```
--> Do you want to build from scratch [Y/N]?
```
_(Type "y" )_
```
--> What you want to build [WEB/BATCH/OAEI]?
```
_(Type "web" )_ <br>
_( Now it will check both the models are present or not. If not then stop the process and Follow [Setup Guide](https://github.com/dbpedia/linking/wiki/Setup_Guide) )_

_( Now open browser (eg: Firefox, Chrome), and go to **http://localhost:8080/OntoSimilarity/** )_ <br>
_( Browse and Upload the source and target owl files )_<br> 
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/OnConn_Home.png" height="200" width="700"> <br> 
_( The output alignment file will be generated )_<br> 
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/OntoConn_Result.png" height="200" width="700">

### 2) If you already created the docker image then follow the below instructions.
```
./ontobuilt.sh prod start
```
_(For windows user, >> ontobuilt.sh prod start )_ <br>
_(Then it will ask )_
```
--> Do you want to build from scratch [Y/N]?
```
_(Type "n" )_
```
--> What you want to build [WEB/BATCH/OAEI]?
```
_(Type "web" )_ <br>
_( Now it will check both the models are present or not. If not then stop the process and Follow [Setup Guide](https://github.com/dbpedia/linking/wiki/Setup_Guide) )_

_( Now open browser (eg: Firefox, Chrome), and go to **http://localhost:8080/OntoSimilarity/** )_ <br>
_( Browse and Upload the source and target owl files )_<br> 
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/OnConn_Home.png" height="200" width="700"> <br> 
_( The output alignment file will be generated )_<br> 
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/OntoConn_Result.png" height="200" width="700">

## OntoConnect UI STOP
```
./ontobuilt.sh prod stop
```
_(For windows user, >> ontobuilt.sh prod stop )_
```
--> What you want to build [WEB/BATCH/OAEI]?
```
_(Type "web" )_ <br>
## OntoConnect UI DELETE
```
./ontobuilt.sh prod del
```
_(For windows user, >> ontobuilt.sh prod del )_
```
--> What you want to build [WEB/BATCH/OAEI]?
```
_(Type "web" )_ <br>