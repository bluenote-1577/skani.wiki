In this tutorial, we will go through a basic introduction to clustering MAGs (or genomes) using skani. 

### Requirements:

1. [skani](https://github.com/bluenote-1577/skani) is installed and the [clustermap_triangle.py](https://github.com/bluenote-1577/skani/blob/main/scripts/clustermap_triangle.py) script is downloaded for visualizing clustering. 
2. Python3 is installed and seaborn, numpy, and scipy are installed. To install, simply run `pip install seaborn numpy scipy`. This is needed to visualize the clustering. 
3. (Optional) [Mash](https://github.com/marbl/Mash) is installed. 

## 1. Download the MAGs for clustering

We will be using MAGs from [Pasolli et al. (2019)](https://www.sciencedirect.com/science/article/pii/S0092867419300017), which constructed hundreds of thousands of MAGs from short-read sequencing. 

We will work with a specific set of ~200 genomes that have already been binned at the species level. To get these genomes, do

```
git clone https://github.com/bluenote-1577/skani-test
```

The genomes are available in `skani-test/2328`. These genomes were classified as Alistipes ihumii (also the same set of genomes used in our skani paper; figure 1). 

## 2. Performing all-to-all ANI comparisons

Now we will have to calculate ANI between all genomes. This is equivalent to constructing a pairwise similarity matrix. To do this, simply do

```sh
skani triangle skani-test/2328/* -t (threads) > skani_matrix.txt
skani triangle skani-test/2328/* -t (threads) --robust > robust_skani_matrix.txt
#optional if you have Mash installed
mash triangle skani-test/2328/* -p (threads) > mash_matrix.txt
```

with the `(threads)` replaced by the number of threads you want to use for computing the ANI similarity matrix.

The first line uses skani to construct an all-to-all ANI matrix. The second line usees the `--robust` option, which calculates the ANI by trimming off the bottom 90th and upper 10th quantile nucleotide identity estimates; we found this option gives slightly better clusterings, but it biases the ANI upwards. 

The output `skani_matrix.txt` is a lower-triangular [phyllip](https://mothur.org/wiki/phylip-formatted_distance_matrix/) matrix that we can process. With 20 threads, this took my workstation about ~4 seconds. Mash took about ~1 second. 

## 3. Visualizing the clustered heatmap

We provide a helper script called [clustermap_triangle.py](https://github.com/bluenote-1577/skani/blob/main/scripts/clustermap_triangle.py) for clustering lower-triangular similarity matrices that Mash and skani output. To obtain this script, either clone the skani repository or do

```
wget https://raw.githubusercontent.com/bluenote-1577/skani/main/scripts/clustermap_triangle.py
```

Make sure the python libraries outlined in the Requirements are installed, then specify one of the following commands to visualize the clustered ANI matrix
```sh
python clustermap_triangle.py skani_matrix.txt
python clustermap_triangle.py robust_skani_matrix.txt
#if the Mash ANI matrix was calculated
python clustermap_triangle.py mash_matrix.txt
```



