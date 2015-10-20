# Cluster analysis

An excellent general review of clustering techniques was given by Jain et al. (1999). Clustering is a non-trivial task which requires several decisions to be made about a similarity or distance measure, clustering algorithm, validation criterion and (validation) dataset used. The main caveats of large-scale clustering include the computational complexity (scalability) of algorithms used. A  clustering  algorithm  can  partition  the  input  data  into  disjoint  (non-overlapping) groups  in  such  a  way  that  the  within-group  similarities  are  maximized  while  the between-group similarities are minimized.  One might also use an external criterion function that measures the similarity between the predicted and reference partitions; the  optimal  partition  of  all  computed  ones  is  the  one  that  maximizes  the  value  of such a criterion function (Duda et al., 2000). A  similarity-based  clustering  involves  two  important  processes  namely  the  calculations  of  similarities  between  individual  data  points  as  well  as  between  entire clusters.   According  to  the  latter  the  clustering  algorithms  are  classified  into  three linkage categories namely single-, average- and complete-linkage.  Specifically, these linkage criteria are implemented into computations  as  mathematical  functions  that  return  the  minimum  (nearest  neighbor or single link), average (average link) or maximum (complete link) value of all distances  between  individual  data  points.   In  graph-theoretical  terms,  the  type  of linkage relates to the concepts of closeness and connectivity between nodes in a graph. Methods based on single-linkage and complete-linkage correspond  to  finding  maximal  connected  subgraphs and maximal completely-connected subgraphs (cliques), respectively.  Whilst the former yields somewhat 'loose' clusters,  the latter results in 'tight' clusters.  The average-linkage is in fact an intermediate between the two methods. The major computational bottleneck for similarity-based clustering is the calculation of all-versus-all sequence similarities because this computation does  not  scale  linearly  but  quadratically  with  respect  to  the  number  of  data points.

Any unsupervised method such as clustering requires results to be evaluated using some kind of validation method.  The aim of cluster validation is to show the strengths and  weaknesses  of  a  clustering  method  on  dierent  benchmark  datasets.   For  this, many  validation  techniques  have  been  developed  in  the  domain  of  data-mining  in general  (Halkidi  et  al.,  2001)

### Libraries/command-line tools:

[Python: scikit-learn](http://scikit-learn.org/stable/modules/clustering.html#)

[Python/C++: Barnes-Hut t-SNE](https://github.com/lvdmaaten/bhtsne)

[C: Markov Cluster Algorithm (MCL)](http://micans.org/mcl/)

[C: Netclust](https://github.com/arnikz/netclust)

[R packages](http://www.statmethods.net/advstats/cluster.html)

[Java: ELKI](http://elki.dbs.ifi.lmu.de/)

### Common Image Source Identification Application

[Matlab source and documentation](http://dde.binghamton.edu/download/camera_fingerprint/)

### References:

[[1](http://www.cs.rutgers.edu/~mlittman/courses/lightai03/jain99data.pdf)] Jain, A. K., Murty, M. N. & Flynn, P. J. (1999) Data clustering: a review ACM computing surveys (CSUR), Acm, 1999, 31, 264-323.

[[2](http://dspace.library.uu.nl/bitstream/handle/1874/848/full.pdf?sequence=1)] van Dongen, S (2000) Graph Clustering by Flow Simulation, PhD thesis, University of Utrecht.

[[3](http://homepage.tudelft.nl/19j49/Thesis_LvdM.pdf) L.J.P. van der Maaten (2009) Feature Extraction from Visual Data. PhD Thesis, Tilburg University, The Netherlands.

[[4](http://www.sciencedirect.com/science/article/pii/S0047259X06002016)] Meila, M. (2007) Comparing clusterings: an information based distance, J  Multivar Anal 98, 873-895.

[[5](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-0471056693.html)] Duda, R. O., Hart, P. E. and Stork, D. G. (2000) Pattern Classification (2nd Edition), Wiley-Interscience, New York, USA.

[[6](http://link.springer.com/article/10.1023/A%3A1012801612483#page-1)] Halkidi,  M.,  Batistakis,  Y.  and  Vazirgiannis,  M. (2001) On  Clustering  Validation Techniques., J Intell Inf Syst 17, 107-145.

[[7](http://dl.acm.org/citation.cfm?doid=1656274.1656286)] Zimek, A. (2009) Correlation clustering, ACM SIGKDD Explorations Newsletter 11 (1), 53–54.
