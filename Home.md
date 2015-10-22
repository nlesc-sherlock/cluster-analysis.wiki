# Cluster analysis

An excellent general review of clustering techniques is given by Jain et al. (1999). In general, the goal of clustering is to partitions an input data set into non-overlapping (disjoint) groups based on (sparse) similarity matrix in  such  a  way  that  the  within-group  similarities  are  maximized  while  the between-group similarities are minimized. Some algorithms also enable to cluster data into overlapping groups - wherein each member is associated with a group membership score (probability).

Clustering is a non-trivial task that involves multiple steps such as data pre-processing (outliers), similarity/distance calculations between data points and clusters themselves, cluster detection and validation. In particular, decisions needs to be made about a similarity/distance measure, clustering algorithm (e.g. agglomerative vs. divisive, hierarchical vs. flat etc.), and a validation criterion and dataset. Each clustering  method has pros and cons which can be investigated on different benchmark datasets. For  this, many  validation  techniques  have  been  developed  in  the  domain  of  data-mining (Halkidi  et  al.,  2001; Meila, 2007).

Clustering  algorithms can also be classified according to the way similarities/distances are computed between clusters (linkage categories) namely single-, average- and complete-linkage. These linkage criteria are implemented as functions that return the  minimum  (nearest  neighbor or single link), average (average link) or maximum (complete link) value of all similarities between data points. In  graph-theoretic terms, the  type of linkage relates to the concepts of closeness and connectivity between nodes in a graph. Methods based on single-linkage and complete-linkage correspond  to  finding  maximal  connected  subgraphs and maximal completely-connected subgraphs (cliques), respectively.  Whilst the former yields somewhat 'loose' clusters,  the latter results in 'tight' clusters.  An intermediate between the two is the average-linkage method.

One of the major computational bottleneck in similarity-based clustering is the calculation of all-versus-all similarities as the computation scales quadratically with  respect  to  the  number  of  data points.


### Libraries/command-line tools:

[Python: scikit-learn](http://scikit-learn.org/stable/modules/clustering.html#)

[C++/Python/R/Matlab bindings: Barnes-Hut t-SNE](https://github.com/lvdmaaten/bhtsne)

[C: Markov Cluster Algorithm (MCL)](http://micans.org/mcl/)

[C: Netclust](https://github.com/arnikz/netclust)

[C: Normalized Compression Distance (NCD)](https://github.com/rudi-cilibrasi/libcomplearn)

[R packages](http://www.statmethods.net/advstats/cluster.html)

[Java: ELKI](http://elki.dbs.ifi.lmu.de/)

[Java: Carrot2](https://github.com/carrot2/carrot2)

[Java: MINE statistics](http://www.exploredata.net/Technical-information)

[Matlab: Spectral Clustering Toolbox](http://www.stat.washington.edu/spectral/)


### Common Image Source Identification Application

[Matlab source and documentation](http://dde.binghamton.edu/download/camera_fingerprint/)  
[Dresden image database](http://forensics.inf.tu-dresden.de/ddimgdb/locations)

## Summary of Noise Analysis 
### Backround information:Here we considered only the noise from the image data. Our purpose here is to investigate; if by using simple statistical statistics, are we able to identify patterns that would help us cluster similar images together. All these data are in binary format.

Following steps were carried:

Step 1: We had a visual inspection of these data.  Data shows continuous uniform distribution. The variation appears to be subtle. Therefore we used Fourier transformed data to look at the visual patterns.

The distribution after transformation looks below.



Step 2. Based on our initial analysis (without data transformatioin) we were not able to cluster the images together. Therefore our main problem here was to extract meaningful features from this dataset.

Step 3. We focused on simple statistics such as minimum, maximum, mean, median, standard deviation, skewness and kurtosis. 
There are several advantages to this approach fast computation and reduced dimensionality


############ R code to run this analysis  #############

files<-list.files("/var/scratch/bwn200/temp/",pattern="*.dat")

# The dimensions of a particular image noise is 2592*1944*4 (row*col*bytes)
# It is in total one big array of noise 2592 is the rows, 1944 are the columns and 4 represents the byte size

ss<-NULL
for(i in 1:length(files)){
  con <- file(paste("/var/scratch/bwn200/temp/",files[i],sep=""), "rb")
  dim <- readBin(con, "integer",20155392)
  fname← cbind(files[i],min(dim),max(dim),mean(dim),median(dim),sd(dim),skewness(dim),kurtosis(dim))
  ss<-rbind(ss,fname)
  print(fname)
  close(con)
}
  
Step 4.  We extracted these features initially focusing only on a subset of this data that represents Kodak Camera. These consisted of 304 image data.


Step 5. Ideally we should use HPC and perform spectrum analysis to perform feature selection. This would also enable us to extract frequency and period of each spectrum from within the distribution.
During this sprint we used similar approximate measures “if not exact” in the form of “skewness”and “kurtosis”.

Step 6. We used two clustering algorithms, namely; Hierarchical and K-Means

Results of Hierarchical Cluster:

########### Code base ##############

## Hierarchical clustering
d <- dist(as.matrix(summaryNoise)) # distance matrix
fit <- hclust(d) 
plot(fit) # display dendogram




Results of K-Means Cluster:

############## Code base ###############
# K-Means Cluster Analysis
fit <- kmeans(summaryNoise[,2:8], 6) # 5 cluster solution
# get cluster means 
aggregate(summaryNoise[2:8],by=list(fit$cluster),FUN=median)
# append cluster assignment
mydata <- data.frame(summaryNoise[,2:8], fit$cluster)
table(mydata[,8])


a. Assumption based on 4 clusters: 87   63   43   111

b. Assumption based on 6 cluster : 15   50   63   39   75   62



Future Direction:
Based on current information we were not able to investigate spectrum statistics as provided by “seewave” package.  We could use additional features from this package to enrich our dataset for more accurate clustering.

Partitioning of the distribution and performing summary statistics on each of them could also be considered as a next step.





### References:

[[1](http://www.cs.rutgers.edu/~mlittman/courses/lightai03/jain99data.pdf)] Jain, A. K., Murty, M. N. & Flynn, P. J. (1999) Data clustering: a review, ACM computing surveys (CSUR), Acm, 1999, 31, 264-323.

[[2](http://dspace.library.uu.nl/bitstream/handle/1874/848/full.pdf?sequence=1)] van Dongen, S. (2000) Graph Clustering by Flow Simulation, PhD thesis, University of Utrecht, The Netherlands.

[[3](http://homepage.tudelft.nl/19j49/Thesis_LvdM.pdf)] van der Maaten, L.J.P. (2009) Feature Extraction from Visual Data, PhD Thesis, Tilburg University, The Netherlands.

[[4](http://www.sciencedirect.com/science/article/pii/S0047259X06002016)] Meila, M. (2007) Comparing clusterings: an information based distance, J  Multivar Anal 98, 873-895.

[[5](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-0471056693.html)] Duda, R. O., Hart, P. E. and Stork, D. G. (2000) Pattern Classification (2nd Edition), Wiley-Interscience, New York, USA.

[[6](http://link.springer.com/article/10.1023/A%3A1012801612483#page-1)] Halkidi,  M.,  Batistakis,  Y.  and  Vazirgiannis,  M. (2001) On  Clustering  Validation Techniques., J Intell Inf Syst 17, 107-145.

[[7](http://dl.acm.org/citation.cfm?doid=1656274.1656286)] Zimek, A. (2009) Correlation clustering, ACM SIGKDD Explorations Newsletter 11 (1), 53–54.

[[8](http://homepages.cwi.nl/~paulv/papers/cluster.pdf)] Cilibrasi, R. and Vitanyi, P.M.B. (2005) Clustering by compression, IEEE Transactions on Information Theory, 51, 1523-1545.
