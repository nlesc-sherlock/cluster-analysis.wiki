### Backround information:

Here we considered only the noise from the image data. Our purpose here is to investigate; if by using simple statistical statistics, are we able to identify patterns that would help us cluster similar images together. All these data are in binary format.

Following steps were carried:

Step 1: We had a visual inspection of these data.  Data shows continuous uniform distribution. The variation appears to be subtle. Therefore we used Fourier transformed data to look at the visual patterns.

The distribution after transformation looks below.



Step 2. Based on our initial analysis (without data transformatioin) we were not able to cluster the images together. Therefore our main problem here was to extract meaningful features from this dataset.

Step 3. We focused on simple statistics such as minimum, maximum, mean, median, standard deviation, skewness and kurtosis. 
There are several advantages to this approach fast computation and reduced dimensionality


#### R code to run this analysis  

files<-list.files("/var/scratch/bwn200/temp/",pattern="*.dat")

The dimensions of a particular image noise is 2592*1944*4 (row*col*bytes)
It is in total one big array of noise 2592 is the rows, 1944 are the columns and 4 represents the byte size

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

Code for Hierarchical clustering
d <- dist(as.matrix(summaryNoise)) # distance matrix
fit <- hclust(d) 
plot(fit) # display dendogram



Results of K-Means Cluster:

fit <- kmeans(summaryNoise[,2:8], 6) # 5 cluster solution
get cluster means 
aggregate(summaryNoise[2:8],by=list(fit$cluster),FUN=median)
append cluster assignment
mydata <- data.frame(summaryNoise[,2:8], fit$cluster)
table(mydata[,8])


a. Assumption based on 4 clusters: 87   63   43   111

b. Assumption based on 6 cluster : 15   50   63   39   75   62


Future Direction:
Based on current information we were not able to investigate spectrum statistics as provided by “seewave” package.  We could use additional features from this package to enrich our dataset for more accurate clustering.

Partitioning of the distribution and performing summary statistics on each of them could also be considered as a next step.