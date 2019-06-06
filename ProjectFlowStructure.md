The project is divided into two parts.
* Java Component
* Python Component

The following steps are specific to [Anatomy Data Set](https://github.com/dbpedia/linking/wiki/DataSet#Anatomy_Dataset) 

**1. Java Component**
***

1. [The first part](#1.1) is identifying the information need to be captured which can be used later in the similarity process.
For the linking process, we have considered the following information of a class. <br> 
  a. Label of the class. <br>
  b. IRI of the class. <br>
  c. Parent classes of the class. <br>
  d. Child classes of the class. <br>
  e. Equivalent classes of the class. <br>
  f. Disjoint classes of the class. <br>
  g. Restriction (such as "part of") <br>
<table><tr><td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/ClassDiagramOntoSimCls.png" height="300" width="300"/>
</td></tr><tr><td>Class Diagram of Ontology Class/Concept</td></tr>
</table>

We have also created Model class for Object Property and Relation which will be used later for training and testing data.
<table><tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/ClassDiagramOntoSimRel.png" height="200" width="200"/>
</td>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/ClassDiagramOntoSimObjProp.png" height="200" width="200"/>
</td>
</tr><tr>
<td>Class Diagram of Ontology Object Property</td>
<td>Class Diagram of Ontology Class/Concept Relation</td>
</tr>
</table>

2. [The second part](1.2) is parsing of ontology. We have used two main components. <br>
   2.a [OWL API](https://github.com/owlcs/owlapi/) <br>
   2.b [HermiT Reasoner](http://www.hermit-reasoner.com/java.html) <br>

Using both of these, we have populated necessary information for Class/Concept, Object Property, and Relation such as label, IRI, Parent class, Child class, Equivalent class, Disjoint class, and restriction.  

3. [The third part](1.3) is creating a web component which will be used to upload the source and target ontology (example human and mouse ontology for Anatomy Dataset)

<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/WebHomeComponent.png" height="200" width="250"/>
</td>
</tr><tr>
<td>Ontology Similarity HomePage</td>
</tr>
</table>

The Java component is for reading and parsing the source and target ontology and produce JSON files which contain all the information.

**2. Python Component**
***

1. [The first part](#2_1) modifying labels for each class/concept, object property and relation. We have used the following techniques. <br>
  a. Remove special characters like "'", "_", "-", "/", "(", ")", "," <br>
  b. Remove stop words like "of","the","system","a","all","at","or", "and", "to", "with". <br>
  c. Use lemmatization (https://www.nltk.org) <br>
  d. Change roman letters to numeric. <br>
  e. Change abbreviation to full form. (specific to Anatomy Data set)<br>