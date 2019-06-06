*** The following things are done. ***

### Week-1 (May 27, 2019 - Jun 2, 2019)
1. [Model class](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure/#1.1) for the class/concept of ontology.
2. [Model class](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure/#1.1) for the Object Property and Relation (i.e parent, child, equivalent, disjoint, restriction)
3. [Web Component](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure/#1.3), Created a web page to upload multiple files (i.e source and target ontology) from a browser (Tested in Firefox only).<br>
We have tried different multipart libraries and end up using Apache File upload util.
4. [Ontology Parsing](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure/#1.2) using OWL API and HermiT reasoner.<br>
We have also tried FaCT++ reasoner.
5. Anonymous meta information (e.g. Restriction, equivalent, disjoint classes of the immediate parent class) are added.

```diff
+ Accomplished : <br>
Reading and Parsing Ontology file is done. Web component is also created, where a user can upload source and <br>target ontology and get json output for classes/concepts, Object Property, and Relation.
- Pending : <br>
The model/java pojo class created according to the Anatomy dataset. In future, it will be modified according to <br> other data sets.
```
### Week-2 (Jun 2, 2019 - Jun 9, 2019)
1) [Reading Json Files and Modifying labels](https://github.com/dbpedia/linking/wiki/ProjectFlowStructure/#2.1) of each class, object property, and relation.
2) 
