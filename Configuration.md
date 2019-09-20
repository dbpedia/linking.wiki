## Hardware:

1. Preferable hardware is a GPU system. <br>
 For example, 2 NVIDIA TESLA K80 (or similar) with space 100GB.
(GPU is only needed for neural network training purpose) 
1. The application can be run using docker in CPU system.
The application is tested in the following system.
(MacOS-Mojave, Processor-3.1 GHz Intel Core i7, Memory-16 GB, Space 100GB)
(The only constraint is, Docker memory should be at least 10GB to run the entire process)
1. Google Colab (https://colab.research.google.com/notebooks/welcome.ipynb#recent=true)

## Installation Tool:
1. [Docker](https://www.docker.com/) (Docker community Version 2.0.0.3)
(The only constraint is, Docker memory should be at least 10GB to run the entire process)

## Software: 
1. Ontology (source ontology and target ontology) parsing
   1. Eclipse (version Mars or any newer release) 
   1.  Java (1.8 or any newer release) 
   1.  Maven (m2 eclipse) 
   1.  OWL API (https://github.com/owlcs/owlapi) 
   1.  Apache Jena (https://jena.apache.org/) 
   1.  Apache Tomcat (https://tomcat.apache.org) (version 8.0.30 or newer)

2. Data Manipulation 
    1. Python 3.6.5 

3. Neural Network and visualization 
   1. pytorch (https://pytorch.org/) <br>
      Version - 1.1.0 
   1. keras (https://keras.io/) <br>
      Version - 2.2.4 
   1. tensorflow (https://www.tensorflow.org/) <br>
      Version - 1.13.1

4. python packages 
   1. nltk, re, json, traceback, numpy,  datetime, operator, math, collections 
   1. fastText (https://github.com/facebookresearch/fastText.git) 

5. Browser
   1. We have tested the code in Firefox(Version 69.0.1 (64-bit)) and Chrome(Version 77.0.3865.90 (Official Build) (64-bit)).