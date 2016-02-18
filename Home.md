# Cluster analysis

An excellent general review of clustering techniques is given by Jain et al. (1999). In general, the goal of clustering is to partitions an input data set into non-overlapping (disjoint) groups based on (sparse) similarity matrix in  such  a  way  that  the  within-group  similarities  are  maximized  while  the between-group similarities are minimized. Some algorithms also enable to cluster data into overlapping groups - wherein each member is associated with a group membership score (probability).

Clustering is a non-trivial task that involves multiple steps such as data pre-processing (outliers), similarity/distance calculations between data points and clusters themselves, cluster detection and validation. In particular, decisions needs to be made about a similarity/distance measure, clustering algorithm (e.g. agglomerative vs. divisive, hierarchical vs. flat etc.), and a validation criterion and dataset. Each clustering  method has pros and cons which can be investigated on different benchmark datasets. For  this, many  validation  techniques  have  been  developed  in  the  domain  of  data-mining (Halkidi  et  al.,  2001; Meila, 2007).

Clustering  algorithms can also be classified according to the way similarities/distances are computed between clusters (linkage categories) namely single-, average- and complete-linkage. These linkage criteria are implemented as functions that return the  minimum  (nearest  neighbor or single link), average (average link) or maximum (complete link) value of all similarities between data points. In  graph-theoretic terms, the  type of linkage relates to the concepts of closeness and connectivity between nodes in a graph. Methods based on single-linkage and complete-linkage correspond  to  finding  maximal  connected  subgraphs and maximal completely-connected subgraphs (cliques), respectively.  Whilst the former yields somewhat 'loose' clusters,  the latter results in 'tight' clusters.  An intermediate between the two is the average-linkage method.

One of the major computational bottleneck in similarity-based clustering is the calculation of all-versus-all similarities as the computation scales quadratically with  respect  to  the  number  of  data points.


### Clustering tools and libraries:

[Python: scipy.cluster.hierarchy](http://docs.scipy.org/doc/scipy-0.14.0/reference/cluster.hierarchy.html#module-scipy.cluster.hierarchy)

[Python: scikit-learn](http://scikit-learn.org/stable/modules/clustering.html#)

[C++/Python/R/Matlab bindings: Barnes-Hut t-SNE](https://github.com/lvdmaaten/bhtsne)

[C: Markov Cluster Algorithm (MCL)](http://micans.org/mcl/)

[C: Netclust](https://github.com/arnikz/netclust)

[R packages](http://cran.cnr.berkeley.edu/web/views/Cluster.html)
 
[Java: ELKI](http://elki.dbs.ifi.lmu.de/)

[Java: Carrot2](https://github.com/carrot2/carrot2)

[Matlab: Spectral Clustering Toolbox](http://www.stat.washington.edu/spectral/)

[Computational phylogenetics tools](http://evolution.gs.washington.edu/phylip/software.html)

### Misc tools and libraries:

[C: CompLearn/Normalized Compression Distance (NCD)](http://complearn.org)

[Java: MINE statistics](http://www.exploredata.net/Technical-information)

### Tutorials

[SciPy Hierarchical Clustering and Dendrogram Tutorial](https://joernhees.de/blog/2015/08/26/scipy-hierarchical-clustering-and-dendrogram-tutorial/)

[Another SciPy Hierarchical Clustering Tutorial](http://mscbio2025.csb.pitt.edu/notes/clustering.slides.html#/)

[Optimizing Parallel Reduction in Cuda](https://docs.nvidia.com/cuda/samples/6_Advanced/reduction/doc/reduction.pdf)

### Evaluating the results of clustering

[Theory on evaluating clustering results](http://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-clustering-1.html)

[SciKit-Learn's manual on cluster evaluation](http://scikit-learn.org/stable/modules/clustering.html#clustering-performance-evaluation)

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

### Porting the Normalized Cross Correlation (NCC) Java Code to a GPU

Unlike e.g. PeakToCorrelationEnergy NCC was not ported to a GPU yet. 

NCC consists of two parts: sumSquared and computeNCC.
It was first run on a GPU using a single threadblock, next multiple threadblocks were applied resulting in a data througput close to half the theoretical maximum memory bandwidth.

Some experiments were done changing LARGETB = 1024 (and hence threads = 1024 in compare/NormalizedCrossCorrelation.java). We tried LARGETB = 512 and 2048, but no significant speedup or slowdown was observed. Also, reducing_thread_blocks = num_sm was altered to reducing_thread_blocks = 2* num_sm and 4 * num_sm, but again this had no observable effect on the processing times.

![](https://github.com/nlesc-sherlock/cluster-analysis/blob/master/image20160218_120037872.jpg)

Above are indicated phases 1 and 2 of the reduction algorithms, they apply to both sumSquared and computeNCC. We thought of using warpReduce in phase 2, as suggested in the [Optimizing Parallel Reduction in Cuda](https://docs.nvidia.com/cuda/samples/6_Advanced/reduction/doc/reduction.pdf) presentation. However, phase 2 takes much less time ( ~ 1%) than phase 1, so there is no point in optimizing phase 2. Also, enhancements such as warpReduce make the code much less readable, so we did not apply it.

ComputeNCC and sumSquared take about the same amount of time on both a CPU and a GPU.

### Common Image Source Identification Application

[Matlab source and documentation](http://dde.binghamton.edu/download/camera_fingerprint/)  
[Dresden image database](http://forensics.inf.tu-dresden.de/ddimgdb/locations)


## Summary of Noise Analysis 
[Summary of Noise Analysis](https://github.com/nlesc-sherlock/cluster-analysis/wiki/Summary-of-Noise-Analysis)  




### References:

[[1](http://www.cs.rutgers.edu/~mlittman/courses/lightai03/jain99data.pdf)] Jain, A. K., Murty, M. N. & Flynn, P. J. (1999) Data clustering: a review, ACM computing surveys (CSUR), Acm, 1999, 31, 264-323.

[[2](http://dspace.library.uu.nl/bitstream/handle/1874/848/full.pdf?sequence=1)] van Dongen, S. (2000) Graph Clustering by Flow Simulation, PhD thesis, University of Utrecht, The Netherlands.

[[3](http://homepage.tudelft.nl/19j49/Thesis_LvdM.pdf)] van der Maaten, L.J.P. (2009) Feature Extraction from Visual Data, PhD Thesis, Tilburg University, The Netherlands.

[[4](http://www.sciencedirect.com/science/article/pii/S0047259X06002016)] Meila, M. (2007) Comparing clusterings: an information based distance, J  Multivar Anal 98, 873-895.

[[5](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-0471056693.html)] Duda, R. O., Hart, P. E. and Stork, D. G. (2000) Pattern Classification (2nd Edition), Wiley-Interscience, New York, USA.

[[6](http://link.springer.com/article/10.1023/A%3A1012801612483#page-1)] Halkidi,  M.,  Batistakis,  Y.  and  Vazirgiannis,  M. (2001) On  Clustering  Validation Techniques., J Intell Inf Syst 17, 107-145.

[[7](http://dl.acm.org/citation.cfm?doid=1656274.1656286)] Zimek, A. (2009) Correlation clustering, ACM SIGKDD Explorations Newsletter 11 (1), 53–54.

[[8](http://homepages.cwi.nl/~paulv/papers/cluster.pdf)] Cilibrasi, R. and Vitanyi, P.M.B. (2005) Clustering by compression, IEEE Transactions on Information Theory, 51, 1523-1545.