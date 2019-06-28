We have two types Setup.<br>
1) Docker Setup <br>
2) Source Code Setup <br>

Before setup check the software details mentioned in [Configuration] (https://github.com/dbpedia/linking/wiki/Configuration)

### 1) Docker Setup 

### 2) Source Code Setup

In Source Code Setup, there are mainly three parts.
### 2.1) UI setup

### 2.2) Java part setup
2.2.1) Download the [code](https://github.com/dbpedia/linking.git) from the GitHub. <br>
2.2.2) Download the [Eclipse IDE](https://www.eclipse.org) (version Mars or any newer release). <br>
2.2.3) Download the [JAVA](https://www.oracle.com) (1.8 or any newer release). <br>
2.2.4) Now open a workspace in Eclipse IDE. Before importing the code please make sure the following. <br>
a) Eclipse>Preferences>Java>Installed JREs>Add>Standard VM>Next>Directory>(Select downloaded JDK 1.8 folder)>(Provide JRE name)>Finish.<br>
b) Now import the java code. (linking/linking_java/OntoSimilarity/ -- OntoSimilarity(Maven Java project))
 Project>Properties>Java Build Path>Libraries>Workspace default JRE<br>
c) Project>Properties>Java Compiler>(Select Compiler complience level - 1.8)<br>
d) If Eclipse has version Mars or any newer release then the plugin [M2Eclipse](https://www.eclipse.org/m2e/) should be included beforehand. If it is not included add the plugin beforehand in Eclipse.<br>
d) Now Add Web Server. Download [Apache Tomcat](https://tomcat.apache.org) (version 8.0.30 or newer). <br>
First Select Servers Panel>Select Apache>Select Tomcat v8.0 Server>Browse the Tomcat Installation directory>Finish
e) Now Add the project and run.


### 2.3) Python part setup
This part is not integrated with UI.
For Python part, run as simple python program.
python3 <file-name>