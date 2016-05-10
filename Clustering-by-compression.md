## Clustering by compression: normalized compression distance (NCD)

We are presented with unknown data and the question is to determine the similarities/distances between the data points and then group like with like together. However, for computing feature-based similarities one needs to know what features to look for (e.g. alignments of DNA or protein sequences, word frequencies, pitch or rhythm in music etc.) _[NCD](http://complearn.org/ncd.html)_ is a new parameter-free, _universal_ and _robust_ metric based on normalized information distance ([Cilibrasi and Vitanyi, 2005](http://homepages.cwi.nl/%7Epaulv/papers/cluster.pdf)). The key idea behind this method is that whenever one object can be significantly compressed given the information in the other object the two objects are deemed similar. _NCD_ captures the dominant similarity over all possible features for every pair of objects compared, up to the stated precision. It aims to capture every effective distance (e.g. Hamming, Euclidean,  Lempel-Ziv etc.) in a single measure!

**Universality**: _NCD_ approximates the parameter expressing similarity of the dominant feature in all pairwise comparisons.

**Robustness**: Clustering results do not depend much on the type of compressor used (PPMZ, gzip, bzip2 etc.).

_NCD_ can be used as a feature-extraction technique to convert generic objects into finite-dimensional vectors.
This compression-based approach can be used to mine patterns in completely different domains. NCD is part of the [CompLearn](http://complearn.org) suite for discovering and learning patterns using compression-based techniques.

### Installation on DAS-4
First, we tried to install the _CompLearn_ suite from source files (see [GitHub](https://github.com/rudi-cilibrasi/libcomplearn)). However, the installation failed due to older version of _autoconf_ on DAS-4. Nevertheless, we managed to install _CompLearn_ from tarball available [here](http://complearn.org/downloads/libcomplearn-1.1.7.tar.gz) and followed the documentation [here](http://complearn.org/documentation.html). It seems that the latter source files are newer compared to those in the repository.

### Usage

#### compare all files in DIR in all-vs-all manner
`ncd -o <file_prefix> -n -c bzlib -d <DIR> <DIR> # <file_prefix>.nex output file in the NEXUS format`

#### compare two files
`ncd -o <outfile_prefix> -n -c bzlib -f <file1> <file2>`


