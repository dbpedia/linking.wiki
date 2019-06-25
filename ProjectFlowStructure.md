The project is divided into two parts.
* Java Component
* Python Component

The following steps are specific to [Anatomy Data Set](https://github.com/dbpedia/linking/wiki/DataSet#Anatomy_Dataset) 

**1. Java Component**
***
<h6>1.1. The first part</h6> is identifying the information need to be captured which can be used later in the similarity process.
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

<h6>1.2. The second part</h6> is parsing of ontology. We have used two main components. <br>
   2.a <a href="https://github.com/owlcs/owlapi/">OWL API</a> <br>
   2.b <a href="http://www.hermit-reasoner.com/java.html">HermiT Reasoner</a> <br>

Using both of these, we have populated necessary information for Class/Concept, Object Property, and Relation such as label, IRI, Parent class, Child class, Equivalent class, Disjoint class, and restriction.  

<h6>1.3. The third part</h6> is creating a web component which will be used to upload the source and target ontology (example human and mouse ontology for Anatomy Dataset)

<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/WebHomeComponent.png" height="200" width="500"/>
</td>
</tr><tr>
<td>Ontology Similarity HomePage</td>
</tr>
</table>

The Java component is for reading and parsing the source and target ontology and produce JSON files which contain all the information.

**2. Python Component**
***

<h6>2.1. The First part</h6> is modifying labels for each class/concept, object property, and relation. We have used the following techniques. <br>
  a. Remove special characters like "'", "_", "-", "/", "(", ")", "," <br>
  b. Remove stop words like "of","the","system","a","all","at","or", "and", "to", "with". <br>
  c. Use lemmatization (https://www.nltk.org) <br>
  d. Change roman letters to numeric. <br>
  e. Change abbreviation to full form. (specific to Anatomy Data set)<br>

<h6>2.2. The second part</h6> is creating a dictionary from the labels of each class, object property, and relation. The dictionary contains the unique number of words in both source and target ontology.
**The Anatomy data set contains unique 2121 words.**

For example in Anatomy Data set,
`http://human.owl#NCI_C32308(Choroid_Plexus_of_the_Fourth_Ventricle)` is an entity from human ontology. In the dictionary `"Choroid", "plexus", "fourth", and "ventricle"` will be added.

We have used different visualizations to find the frequency of the words and helped to identify the `stop words`, `word abbreviation` etc.

<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/dict_freq_plot.png" height="300" width="800"/>
</td>
</tr><tr>
<td>Line graph for first top 100 Dictionary Word with Frequency</td>
</tr>
</table>
<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/dict_word_cloud.png" height="400" width="800"/>
</td>
</tr><tr>
<td>Word Cloud for Dictionary Word</td>
</tr>
</table>

<h6>2.3. The Third part</h6> is converting each dictionary word to vector form. For this, we have used a pre-trained embedding model named <a href="https://github.com/facebookresearch/fastText">FastText</a>. It will generate 300D vector for each word.

The following image shows the vector value distribution of all words in the dictionary.

<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/DictWordDist.png" height="400" width="800"/>
</td>
</tr><tr>
<td>Vector value distribution of all words in the dictionary</td>
</tr>
</table>

The following image shows a 3D vector presentation of all words in the dictionary. The following image shows the "stomach" word and it's top 10 nearby words.


<table>
<tr>
<td>
<img src="https://github.com/dbpedia/linking/blob/master/diagrams/Dict_Word_projector.png" height="400" width="800"/>
</td>
</tr><tr>
<td>Vector representation of all words in the dictionary</td>
</tr>
</table> 

<h6>2.4. The Fourth part</h6> is converting the entity to vector form. For this, we have considered two ways to get Entity vectors.
The first one is, summing up all the word vectors in an entity. E.g The vector of "Olfactory Nerve" entity is the sum of the vector of the word "Olfactory" and the vector of the word "Nerve".

The second one is, averaging up all the word vectors in an entity. E.g The vector of "Olfactory Nerve" entity is the average of the vector of the word "Olfactory" and the vector of the word "Nerve".

We have checked that the mean vector represents gives the best result.

<table>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/Entity_Word_projector.png" height="400" width="800"/></td></tr>
<tr><td>Mean Vector representation of all Entities</td></tr>
</tr>
</table>

<h6>2.5. The Fifth part</h6> is calculating the <b> word similarity </b>. The word similarity is the similarity score between two entities form Source and Target ontology. It only considers the entity word itself. We have only considered the vector obtained from <a href="https://github.com/facebookresearch/fastText">FastText</a> for each entity.

The first similarity metric is <b>Word Mover’s Distance i.e. WMD</b>. It was proposed as a distance function between text documents. It uses normalized Bag of Words and Word Embeddings (e.g., word2vec) to calculate the distance between documents. It measures the dissimilarity between two text documents as the minimum amount of distance that the embedded words of one document need to "travel" to reach the embedded words of another document.

We have used the WMD to find the minimum distance between two entities from source and target ontology. We have converted the distance to similarity by the following equation. <img src="https://latex.codecogs.com/svg.latex?d(x,y)"/> is the WMD distance from point x to point y.

<img src="https://latex.codecogs.com/svg.latex?\frac{1}{1+d(x,y)}"/>

If we only consider the word similarity based on WMD, the accuracy of predicting correct similar entities is 83.23%.

The second similarity metric is the <b>Cosine similarity</b>. It is a measure of similarity between two non-zero vectors. It is measured by the cosine of the angle between them. Lower the angle between two vectors is more the similarity between them. Following function is the cosine similarity between two data points x and y.

<img src="https://latex.codecogs.com/svg.latex?cos(\pmb&space;x,\pmb&space;y)=\frac{\pmb&space;x\cdot\pmb&space;y}{||\pmb&space;x||\cdot||\pmb&space;y||}"/>

For this, we need to create the vector for each entity. The entity is a group of words. We have considered two ways to find the resultant vector of an entity. The first one is summing up all the vectors(obtained from FastText) of the words present in the entity and the second one is averaging all the vectors(obtained from FastText) of the words present in the entity.

If we only consider the word similarity based on Cosine similarity with summing up word vectors, the accuracy of predicting correct similar entities is 81.09%.

If we only consider the word similarity based on Cosine similarity with averaging word vectors, the accuracy of predicting correct similar entities is 83.56%.

The third similarity metric is the <b>Euclidean similarity</b>. It is a straight-line distance between two points in Euclidean space. Less the distance between two vectors is more the similarity between them. Following function is the eucledian similarity between two data points x and y.

<img src="https://latex.codecogs.com/svg.latex?\sqrt{\sum_{i=1}^n&space;(x_i-y_i)^2}"/>

We have converted the distance to similarity by the following equation.<img src="https://latex.codecogs.com/svg.latex?d(x,y)"/> is the Eucledian distance from point x to point y.

<img src="https://latex.codecogs.com/svg.latex?\frac{1}{1+d(x,y)}"/>

For this, we need to create the vector for each entity. The entity is a group of words. We have considered two ways to find the resultant vector of an entity. The first one is summing up all the vectors(obtained from FastText) of the words present in the entity and the second one is averaging all the vectors(obtained from FastText) of the words present in the entity.

If we only consider the word similarity based on Euclidean similarity with summing up word vectors, the accuracy of predicting correct similar entities is 81.09%.

If we only consider the word similarity based on Euclidean similarity with averaging word vectors, the accuracy of predicting correct similar entities is 83.5%.

<h6>2.6. The Sixth part</h6> is dimensionality reduction using AutoEncoder. The AutoEncoder is a kind of neural network that can compress the input into a latent-space representation. It has two parts, the first one is Encoder which is responsible for compressing the input into a latent-space representation and the second part is Decoder which is responsible for reconstructing the input from the latent space representation.

We have designed AutoEncoder to compress 300d(FastText vector) to low dimensions eg 256d, 224d, 192d, 160d, 128d, 96d, 64d.

<table>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/AutoEncoder.png" height="400" width="800"/></td></tr>
<tr><td>AutoEncoder Neural Network</td></tr>
</table>

<h6>2.7. The Seventh part</h6> is calculating meta similarity. For meta similarity, we have used the Recursive Neural Network.
The Recursive Neural Network is an extension of a Recurrent Neural Network. In Recurrent Neural Network, only sequential input is considered but in Recursive Neural Network, tree or graph based input is considered. The problem with Recurrent Neural Network is sequential input can grow long and during backpropagation, the early words will have very less or no impact on the output. This is known as  the vanishing gradient problem
Hochreiter (1998). Hochreiter and Schmidhuber (1997) proposed Long short term memory i.e. LSTM as Recurrent Neural Network which can remember long sequences.

The recursive neural network is a non-linear model which can learn more deeply. The main advantage of this neural network structure is the input can be of arbitrary length and there is no need to do masking or padding. Each training/testing data can be of any length.

<table>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/RecurrentNeuralNetwork.png" height="400" width="800"/></td></tr>
<tr><td>Recurrent Neural Network</td></tr>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/RecursiveNeuralNetwork.png" height="400" width="800"/></td></tr>
<tr><td>Recursive Neural Network</td></tr>
</tr>
</table>

Before, proceeding to Create a neural network model for calculating meta similarity, we need to consider the following points. <br>
-- The first one is we have unlabelled data, so the training of the model should be unsupervised.<br>
-- The second one is it is a regression problem.<br>
-- The third one is dividing the data into train, validation data set will not help. So we will use the entire source ontology data as train data.<br>
-- The fourth one is we will use the entire target ontology data as test data.<br>
-- The evaluation of the accuracy depends on domain experts opinion.  <br>

Let's first discuss the training part.
Let us consider, the following is a training source ontology data.

Here the concept/class is "h1". "h1" has meta information "parent class", "child class", "equivalent class", "disjoint class" and "restriction class". The parent classes of "h1" are p_1, .. , p_m. The child classes of "h1" are c_1, .. , c_n. The equivalent class of "h1" is "e_1". The disjoint class of "h1" is "d_1". There are two types of restriction of "h1". The first one is "r`" and the other one is "r``". For example, in anatomy data set, each data has two types of restrictions "part of" and "ObsoleteProperty". The "r`" type restrictions of "h1" are r`_1, .., r`_s. The "r``" type restrictions of "h1" are r``_1, .., r``_t.

<table>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/train_eg_1.png" height="400" width="800"/></td></tr>
<tr><td>Train Data example</td></tr>
</tr>
</table>

Our probable Tree Network architecture for calculating meta similarity is as follows.

<table>
<tr><td><img src="https://github.com/dbpedia/linking/blob/master/diagrams/ms_tree_network.png" height="400" width="800"/></td></tr>
<tr><td>Probable Meta Similarity Tree Network</td></tr>
</tr>
</table>