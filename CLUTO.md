## What is CLUTO?
CLUTO is a software package for clustering low and high dimensional datasets and for analysing the characteristics of the various clusters.

CLUTO provides three different classes of clustering algorithms that operate either directly in the object’s feature space or in the object’s similarity space. These algorithms are based on the partition, agglomerative, and graph partitioning paradigms. A key feature in most of CLUTO’s clustering algorithms is that they treat the clustering problem as an optimization process which seeks to maximize or minimize a particular clustering criterion function defined either globally or locally over the entire clustering solution space.

## Using CLUTO via its Stand-Alone Program
CLUTO provides access to its various clustering and analysis algorithms via the vcluster and scluster stand-alone programs. The key difference between these programs is that vcluster takes as input the actual multi-dimensional representation of the objects that need to be clustered (i.e., “v” comes from vector), whereas scluster takes as input the similarity matrix (or graph) between these objects (i.e., “s” comes from similarity). Besides this difference, both programs provide similar functionality.

We have incorporated the vcluster method in our implementation.

**Usage :**  
`vcluster [optional parameters] MatrixFile NClusters`  
`scluster [optional parameters] GraphFile NClusters`

MatrixFile is the name of the file that stores the n objects to be clustered. In vcluster, each one of these objects is considered to be a vector in an m-dimensional space. Similarly, GraphFile, is the name of the file that stores the adjacency matrix of the similarity graph between the n objects to be clustered. The second argument for both programs, NClusters, is the number of clusters that is desired.

**For our use-case :**  
_Converting text-file to a vector-space matrix :_  
`perl doc2mat/doc2mat -mystoplist=stopwords.txt -nlskip=1 -skipnumeric SentencesToCluster.txt ClutoInput.mat`  

_Creating the clusters from the vector-space matrix : _ 
`cluto/Linux/vcluster -clmethod=rbr -sim=cos -cstype=best -niter=100 -seed=45 ClutoInput.mat`


