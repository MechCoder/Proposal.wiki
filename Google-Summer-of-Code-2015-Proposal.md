**Name**: Manoj Kumar

**Email** : manojkumarsivaraj334@gmail.com

**Github** : MechCoder

**Blog** : http://manojbits.wordpress.com/


# Programming Skills
## General
I am Manoj, a senior undergraduate in Mechanical Engineering from Birla Institute of Technology and Science, Goa Campus, interested in machine learning and applied mathematics about to graduate. I most likely will be pursuing graduate studies in Data Science at New York University this fall. I have been active in the open source world for around two years right now and it is safe to say that most of my knowledge comes from pull requests and mailing lists. My major contributions to FOSS include

* Improving the differential equation solver in SymPy as part of Google Summer of Code 2013 (https://github.com/sympy/sympy/wiki/GSoC-2013-Application-Manoj-Kumar:-Improved-ODE-Solver)
* Improving the linear models in scikit-learn as part of Google Summer of Code 2014 (https://github.com/scikit-learn/scikit-learn/wiki/GSoC-2014-Application%3A-Improved-Linear-Models/)

I continued contributing to scikit-learn as part of my bachelor’s thesis. My commits can be seen here (https://github.com/scikit-learn/scikit-learn/commits?author=MechCoder). I have contribute minor patches to joblib, IPython and scipy. As my projects demonstrate, I am comfortable with Python, Scala (ever since I started working with Spark) , Java and C++ . I can pick up any other language quickly, if the need arises. This project would be my first major one involving distributed computing and Apache.

## Contributions to Spark
I have contributed a number of pull requests to Spark and MLlib.

### Merged:
1. Validate K in SVD - https://github.com/apache/spark/pull/3945
2. Sparse Vector - indexing - https://github.com/apache/spark/pull/4025
3. Subsampling in Random Forests - https://github.com/apache/spark/pull/4073
4. Remove bins for unordered features in DecisionTrees - https://github.com/apache/spark/pull/4231
5. Sparse input support - Gaussian Mixture - https://github.com/apache/spark/pull/4459
6. Doc fix in Naive Bayes - https://github.com/apache/spark/pull/4672
7. Python example - Naive Bayes - https://github.com/apache/spark/pull/4834
8. runWithValidation to allow validation while training - https://github.com/apache/spark/pull/4677
9. Add evaluateEachIteration to extract learning curve. - https://github.com/apache/spark/pull/4906

### Unmerged
1. Distributed SVD initialization in Gaussian Mixture - https://github.com/apache/spark/pull/4654
2. Change VectorUDT to object - https://github.com/apache/spark/pull/4099
3. Implementing MatrixUDT - https://github.com/apache/spark/pull/5048

# Abstract:
MLlib has a Python API, which has a few important features missing when compared to the Scala backend. My project involves addition of these features, fixing related issues and improvement of the Scala backend as well

The more important of these features include

1. Support save / load across all models.
2. Support for metrics
3. Support for streaming ML algorithms.
4. Support for distributed linear algebra
5. Simplifying API using DataFrames.


# Implementation details
Note that the specific implementation details cannot be discussed without actually fixing the issues, hence a very generic theme has been provided. My previous experience in Spark would help me to fix on the issues on the fly, without focussing on the many nitty-gritties right now.

## Support save / load across all models
The groundwork of this has already been down by Joseph. K Bradley, by which the metadata is stored in JSON format and the data is stored in Parquet file format. An example for how this is to be done is the Gaussian Mixture Model (https://github.com/apache/spark/pull/4986) . By the end of the summer, all the models (both in Scala and Python) should have a save / load interface implemented.

The models that lack the save / load interface in Scala are described in.
https://issues.apache.org/jira/browse/SPARK-4587 . After this has been fixed, the Python API of the corresponding models can be worked on upon in separate Pull Requests (including the models for which the Python API has not been built yet).

## Support evaluation metrics
The evaluation metrics have not yet been implemented in the Python API, which should be a wrapper around Scala’s already implemented metrics.

The JIRA issue https://issues.apache.org/jira/browse/SPARK-5694 describes the evaluation metrics which are absent in the MLLib Python API. Work has been started on this by Xiangrui Meng in this Pull Request, https://github.com/apache/spark/pull/4863

## Distributed linear algebra
This is related to the issue https://issues.apache.org/jira/browse/SPARK-6100 . The idea is to port mllib.linalg.distributed to the Python API

1. BlockMatrix
2. RowMatrix
3. CoordinateMatrix
4. IndexedRowMatrix
5. DistributedMatrix

## Support for streaming algorithms
Progress has been stalled in this JIRA issue 
https://issues.apache.org/jira/browse/SPARK-3258 related to the implementation of the 
Python bindings of the Streaming + MLLib algorithms, namely

1. Streaming KMeans
2. Streaming Linear Regression.    .         

## Fixing other issues
There have been a number of issues as described by Joseph. K. Bradley over here, https://issues.apache.org/jira/browse/SPARK-6254 which can fill as buffer tasks, in case anyone gets the above mentioned issues fixed before me.


# Timeline
This timeline is highly tentative, given the importance of issues related to the project, but as mentioned there are a number of issues that can fill in. I have no other commitments and working for Spark will be my major priority during this 12 week period

**PreGSoC**
Work on as many issues as possible to increase familiarity with the Spark codebase

**Community Bonding Period**:
Since I am already have fixed a number of issues, this time can be used to increase familiarity and try to get all open Pull Requests merged with the help of the Spark Community.

**Week 1, 2, 3 (25 May - 15 June)** :
1. Implement save / load across pending scala models.
2. Implement Python API's of the pending models.

**Week 4, 5 (16 June - 29 June)**:
Implement support for metrics

**Week 6, 7 (30 June - 13 July)** (Midterm evaluation)
Implement support for distributed linear algebra

**Week 8, 9, 10** (14 July - 3 August)**
Implement support for streaming algorithms

**Week 11, 12** (4 August - 17th August)
Work on simplifying Python MLLib API and other buffer issues.

**Week 13** (17th August - 21st August)
Clean and merge all open Pull Requests (if still open)