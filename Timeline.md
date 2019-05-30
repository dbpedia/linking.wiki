## GSoC timeline - May 27,2019 - August 19,2019

### Week-1 (May 27, 2019 - Jun 2, 2019)

***

* T1_w1: Finalize ontology parsing API and reasoner 
* T2_w1: Finalize Java-Maven-Web architecture 
* T3_w1: Finalize the model for entity 
* T4_w1: Finalize JSON output 
* T5_w1: Check whether the Java-Web part architecture can be used for other data sets without changing the code 
* T6_w1: Documentation 

### Week-2 (Jun 2, 2019 - Jun 9, 2019)

***


* T1_w2: Read the JSON file and modify the string value of each entity 
* T2_w2: Perform data cleaning with lemmatization, stemming, case change, stop words  
* T3_w2: Use different pre-trained models (word2vec, Glove, fastText) to get initial vectors for each entity. 
* T4_w2: Check different methods to get vectors. <br>
1) get word vectors <br>
2) calculate resultant of word vectors <br>
3) calculate normalized resultant of word vectors <br>
4) get sentence vector <br>
* T5_w2: Visualize entity vectors in 3D plot and check whether the initial vectors are correct or not 
* T6_w2: Documentation 

### Week-3 (Jun 10, 2019 - Jun 16, 2019)

***


* T1_w3: Select possible dimensions and distribution of the entity vector. 
* For example, FastText produces 300d vector with range [-6,+6] 
* We will try different dimensions (256d, 128d, 64d, etc) and range and will do a comparative analysis. 
* T2_w3: Finalize autoencoder model 
* T3_w3: Do hyperparameter tuning 
* T4_w3: Use visualization to ensure semantic relations between entities are still intact in low dimension 
* T5_w3: Documentation

### Week-4 (Jun 17, 2019 - Jun 23, 2019)

***

* T1_w4: Calculate word similarity between the source and target entities 
* T2_w4: Use different distance matrices like Cosine, Euclidean, Jaccard, etc
* T3_w4: Documentation

### Week-5 (Jun 24, 2019 - Jun 30, 2019)

***

* T1_w5: Brainstorming for meta similarity
* T2_w5: Generate training and testing data. 
* For example, in the recursive neural network, each training and testing data should be in tree format 
* T3_w5: Visualize and verify each training and testing data are formed correctly or not
* T4_w5: Documentation

### Week-6 (July 1, 2019 - July 7, 2019)

***

* T1_w6: Finalize dynamic recursive model
* T2_w6: Training with the recursive model 
* T3_w6: Hyperparameter tuning 
* T4_w6: Saved learned weights and biases
* T5_w6: Documentation

### Week-7 (July 8, 2019 - July 14, 2019)

***

* T1_w7: Create testing and validating test data
* T2_w7: Testing with pre-trained recursive model
* T3_w7: Save predicted outputs
* T4_w7: Documentation

### Week-8 (July 15, 2019 - July 21, 2019)

***

* T1_w8: Calculate meta similarity 
* T2_w8: Combine meta similarity and word similarity
* T3_w8: Generate ultimate output with a confidence score 
* T4_w8: Documentation

### Week-9 (July 22, 2019 - July 28, 2019)

***

* T1_w9: Generate end to end software component with docker
* T2_w9: Documentation

### Week-10 (July 29, 2019 - Aug 4, 2019)

***

* T1_w10: Consider DBpedia data and make a comparative analysis of how much extra work has to be done for DBpedia data 
* T2_w10: Documentation

### Week-11 (Aug 5, 2019 - Aug 11, 2019)

***

* T1_w11: Finish all documentation. The aim is to publish a quality research paper in top tier conference 

### Week-12 (Aug 12, 2019 - Aug 18, 2019)

***

* T1_w12: Buffer 
