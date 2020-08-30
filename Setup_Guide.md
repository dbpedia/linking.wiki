### OntoConnect Setup
***
Before setup, <br> 
1) Check the software details mentioned in [**Configuration**](https://github.com/dbpedia/linking/wiki/Configuration). Make sure the docker is installed. <br>
2) Then, download two pre-trained models from [**Model**](https://github.com/dbpedia/linking/wiki/Model). Download correct models based on which dataset you are working on. <br>
3) Clone the [dbpedia/linking](https://github.com/dbpedia/linking) to a local system by following instructions. <br>
   * Create a folder (Say "OntoConnect").
   * Change your current directory to "OntoConnect".
     ```
     cd OntoConnect
     ```
   * Clone the git repository. It should create a folder named "linking" and all the files should be downloaded into the "linking" folder.
     ```
     git clone https://github.com/dbpedia/linking.git
     ```
   * Change your current directory to "linking".
     ```
     cd linking
     ```
4) Now Copy the models into the correct folder.
   * fast.bin <br>
<>/linking/OntoSim/linking_python/py_model/model/fasttext/
   * model_final_anatomy.pt <br>
<>/linking/OntoSim/linking_python/py_model/model/onto_model/
5) Now give permission to the entire folder "linking" and everything under "linking" folder. First, make sure you are at the parent folder of the "linking" folder.
   ```
   chmod -R 777 linking
   ```
6) There are three components in OntoConnect.
   * For UI, follow [OntoConnect-UI](https://github.com/dbpedia/linking/wiki/OntoConnect-UI-Setup)
   * For BATCH, follow [OntoConnect-BATCH](https://github.com/dbpedia/linking/wiki/OntoConnect-BATCH-Setup)
   * For OAEI, follow [OntoConnect-OAEI](https://github.com/dbpedia/linking/wiki/OntoConnect-OAEI-Setup)