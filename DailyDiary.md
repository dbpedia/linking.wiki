*** The following things are done. ***

### Week-1 (May 27, 2019 - Jun 2, 2019)
1. [Model class](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#11-the-first-part) for the class/concept of ontology.
2. [Model class](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#11-the-first-part) for the Object Property and Relation (i.e parent, child, equivalent, disjoint, restriction)
3. [Web Component](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#13-the-third-part), Created a web page to upload multiple files (i.e source and target ontology) from a browser (Tested in Firefox only).<br>
We have tried different multipart libraries and end up using Apache File upload util.
4. [Ontology Parsing](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#12-the-second-part) using OWL API and HermiT reasoner.<br>
We have also tried FaCT++ reasoner.
5. Anonymous meta information (e.g. Restriction, equivalent, disjoint classes of the immediate parent class) are added.


_Accomplished_ :
Reading and Parsing Ontology file is done. Web component is also created, where a user can upload source and target ontology and get JSON output for classes/concepts, Object Property, and Relation.<br>
_Pending_ :
The model/java POJO class created according to the Anatomy dataset. In the future, it will be modified according to other data sets.<br>

### Week-2 (Jun 2, 2019 - Jun 9, 2019)
1) [Reading JSON Files and Modifying labels](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#21-the-first-part) of each class, object property, and relation.
2) Creating a [Dictionary](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#21-the-first-part) from the source and target ontologies.
Using different visualizations to clean and prune the labels of classes. We have done these two steps number of times to get correct dictionary values.
3) Use different pre-trained embedding model like Word2Vec, Infersent, FastText to convert dictionary labels to vectors.
[FastText](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#23-the-third-part) works better compare to others.
We used FastText to convert each dictionary word to vector. Now we have vectors of 300d for each unique dictionary words.
4) Use [Word Mover's distance algorithm](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#24-the-fourth-part) to find word similarity.

### Week-3 (Jun 10, 2019 - Jun 16, 2019)
1) Calculate vectors for each entity in both source and target ontology.
2) Use [Cosine similarity](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#25-the-fifth-part) to find word similarity.
3) Use [Euclidean similarity](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#25-the-fifth-part) to find word similarity.


### Week-4 (Jun 17, 2019 - Jun 23, 2019)
1) Read and get an overview of [Auto Encoder](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#26-the-sixth-part).
2) Implement AutoEncoder models for dimension 300d, 256d, 224d, 192d, 160d, 128d, 96d, 64d.  
3) Use [Cosine similarity](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#25-the-fifth-part) to find word similarity with all possible vectors.
4) Use [Euclidean similarity](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#25-the-fifth-part) to find word similarity with all possible vectors.

### Week-5 (Jun 24, 2019 - Jun 30, 2019)
1) Read and get an overview of [Recursive Neural Network](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure#27-the-seventh-part).
2) Created probable [wireframes](https://github.com/dbpedia/linking/wiki/WireFrames)

### Week-6 (July 1, 2019 - July 7, 2019)
1) Created three different components. a) UI, b) java, c) python.
2) In UI we have used angular CLI.
3) Implemented bootstrap, routing, component, rest web service in UI.
4) Implemented jax-rs web service in Java component.
5) Implemented Flask web service in python component.
6) Implemented CORS between web services.
7) Implemented component to convert file to Base64.

### Week-7 (July 8, 2019 - July 14, 2019)
1) Check ANN model by CIDER-CL(OAEI previous participant). They used the reference file to label the training data and make the network training supervised. As our approach is unsupervised the same process will not be useful.
2) Created python web service.
3) Created java web service.
4) Created UI Angular web client.

### Week-8 (July 15, 2019 - July 21, 2019)
1) Started working on python docker.
2) Started working on java docker.
3) Started working on angular docker.
4) Started working on CORS related issues.
5) Combine dockers using docker-compose.

### Week-9 (July 22, 2019 - July 28, 2019)
1) Worked on a new data set. [Large Bio Med](http://www.cs.ox.ac.uk/isg/projects/SEALS/oaei/)
2) Rewrite JAVA and Python code for complex structure in the ontology.
3) Rewrite JAVA and Python code to handle large ontology.

### Week-10 (July 29, 2019 - Aug 4, 2019)
1) Update Docker to run the entire process.

### Week-11 (Aug 5, 2019 - Aug 11, 2019)
1) Added unit test case for Java, Python.
2) Update Docker process.
3) Create shell script to automate the configuration process.
4) Added UI validation
5) Handle Exception and custom exception in UI service, Java Service, Python service.

### Week-12 (Aug 12, 2019 - Aug 18, 2019)
1) Update docker.
2) Finalize project.
3) Finish documentation
