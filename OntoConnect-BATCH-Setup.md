## OntoConnect BATCH Setup
   * [OntoConnect BATCH From Source Code - Video demonstration Link](https://www.youtube.com/watch?v=8AI5-92CJdk)
***
* First, make sure you are in the "**linking**" folder. There should be a bash script file named "**ontobuilt.sh**". <br>
* Second, make sure you are executing the below instructions as the **root user** or as **administrator**.<br>
* Third, make sure before executing the following instructions, the docker should be started in your local machine.<br>
  * pull the **ubuntu 18:04** by below command
    ```
    docker pull ubuntu:18.04
    ```
## 1) OntoConnect BATCH ~ START
#### 1.a) If you are running the batch for the **_first time_**.
```
./ontobuilt.sh prod start
```
* _(For windows user, >> ontobuilt.sh prod start )_ <br>
* _(Then it will ask )_
```
--> Do you want to build from scratch [Y/N]?
```
* _(Type "y" )_
```
--> Choose any one option [WEB/BATCH/OAEI]?
```
* _(Type "batch" )_ <br>
* _( Now it will check both the models are present or not. If not then stop the process and Follow [Setup Guide](https://github.com/dbpedia/linking/wiki/Setup_Guide) )_
```
------> Please Enter Source & Target OWL file path
```
* _(Type the **full path**.)_ <br>
* _(This path should only contain **forward-slash (/)**. For windows user, please change the slashes in the path. Do not **append any slash at the end of the path**. )_ <br>
* _(**Example**:- /Users/xyz/project/OntoConnect/input  )_
* _(The above path should contain both the **input files** (source & target files) and the **output alignment file** would be generated in the same path.)_ <br>
* _(Copy the **input files (source & target files)** into the above path. **Example**, "human.owl" and "mouse.owl" for "Anatomy")_ <br>
* _(**Output alignment file** should be generated in the above path with the current time format (result_yyyy_MM_dd_HH_mm_ss.rdf). **Example**, result_2020_09_08_03_30_44.rdf)_ <br>
```
------> Please Enter Source OWL file name
```
* _(Type only the **source file name** only. **Example**, "human.owl" for "Anatomy")_
```
------> Please Enter Target OWL file name
```
* _(Type only the **target file name** only. **Example**, "mouse.owl" for "Anatomy")_

#### 1.b) If you **_already created_** the docker image then follow the below instructions.
```
./ontobuilt.sh prod start
```
* _(For windows user, >> ontobuilt.sh prod start )_ <br>
* _(Then it will ask )_
```
--> Do you want to build from scratch [Y/N]?
```
* _(Type "n" )_
```
--> Choose any one option [WEB/BATCH/OAEI]?
```
* _(Type "batch" )_
```
------> Please Enter Source & Target OWL file path
```
* _(Type the **full path**.)_ <br>
* _(This path should only contain **forward-slash (/)**. For windows user, please change the slashes in the path. Do not **append any slash at the end of the path**. )_ <br>
* _(**Example**:- /Users/xyz/project/OntoConnect/input  )_
* _(The above path should contain both the **input files** (source & target files) and the **output alignment file** would be generated in the same path.)_ <br>
* _(Copy the **input files (source & target files)** into the above path. **Example**, "human.owl" and "mouse.owl" for "Anatomy")_ <br>
* _(**Output alignment file** should be generated in the above path with the current time format (result_yyyy_MM_dd_HH_mm_ss.rdf). **Example**, result_2020_09_08_03_30_44.rdf)_ <br>
```
------> Please Enter Source OWL file name
```
* _(Type only the **source file name** only. **Example**, "human.owl" for "Anatomy")_
```
------> Please Enter Target OWL file name
```
* _(Type only the **target file name** only. **Example**, "mouse.owl" for "Anatomy")_
## 2) OntoConnect BATCH  ~ STOP
* _(The following instructions will **stop** the OntoConnect BATCH docker container.)_
```
./ontobuilt.sh prod stop
```
* _(For windows user, >> ontobuilt.sh prod stop )_
```
--> Choose any one option [WEB/BATCH/OAEI]?
```
* _(Type "batch" )_ <br>
## 3) OntoConnect BATCH  ~ DELETE
* _(The following instructions will **stop and delete** the OntoConnect BATCH docker container and **delete** the OntoConnect BATCH docker image.)_
```
./ontobuilt.sh prod del
```
* _(For windows user, >> ontobuilt.sh prod del )_
```
--> Choose any one option [WEB/BATCH/OAEI]?
```
* _(Type "batch" )_ <br>