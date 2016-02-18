### Experiences with Hierarchical Clustering

We tried different settings of the threshold as applied in camera_identifiation.py:

threshold = 0.7*linkage[:,2].max()

So we replaced 0.7 by a range of values between 0.5 and 0.9. However, 0.7 turned out to be the best in terms of
 
metrics.adjusted_rand_score(true_clustering, cluster)

This parameter is slightly better when using the 'weighted' method (0.43) in

linkage = dendro.compute_linkage(matrix, method = 'weighted')

instead of 'complete' (0.38).

Also, we tried DBSCAN from sklearn. That gave pretty good results in this way:

db = DBSCAN(eps = 3.2, min_samples = 2, metric='precomputed').fit(matrix)

again, in terms of metrics.adjusted_rand_score(true_clustering, cluster) and similar measures.

However, we are still looking for bigger improvements of the clustering. 

At the end of this sprint session it appears that these improvements came from a different distance matrix -
Ben fixed a number of bugs in the computation of the noise correlations - rather than from different clustering algorithms. 

Anyway, we will have to test these algorithms on the corrected distance matrices. DBSCAN is the first to try, but also sch.linkage(matrix, method=method) need to be reevaluated with Ben's corrections on the distance matrices.
