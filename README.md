## Clustering GoodReads book descriptions.

#### Objective:
* In this project, I will be using a goodreads books dataset. The description column in the dataset will be the main column of interest. I will try to group books by similarity using unsupervised learning, with the goal of finding groups of books that share similarity.
* A benefit of being able to group books this way is that this system could be used in book recommendation.

#### Methods:
* This will primarily be a text clustering project.
* The genre column contains the list of genres that apply to a given book. I will treat this as a ground truth essentially.
* The book descriptions will be cleaned and vectorized using TFIDF
* Using a collection of model types and hyper parameter tuning I will then evaluate the clusters using a couple of metrics and visualizations.
* The metrics will include average jaccard within clusters in which I treat the genres as ground truth labels, as well as silhouette scores of clusters.
* The visualizations will include PCA reduced scatter plots to examine the clustering tendency, as well as wordclouds for further visual inspection of the clusters.


### References
* https://www.datacamp.com/tutorial/what-is-topic-modeling

* https://www.analyticsvidhya.com/blog/2016/08/beginners-guide-to-topic-modeling-in-python/

* https://www.geeksforgeeks.org/data-science/how-to-calculate-jaccard-similarity-in-python/

* https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html

* https://conferences.tiu.edu.iq/iec/wp-content/uploads/2018/02/IEC2017_A16_Improving-TF-IDF-with-Singular-Value-Decomposition-SVD-for-Feature-Extraction-on-Twitter.pdf

* https://www.geeksforgeeks.org/python/python-lemmatization-with-nltk/

* https://scikit-learn.org/stable/api/sklearn.base.html

* https://www.geeksforgeeks.org/machine-learning/building-a-custom-estimator-for-scikit-learn-a-comprehensive-guide/