### ANI calculations for small genomes/reads

skani is not necessarily designed for comparing long-reads or small contigs, but it seems to work relatively well for ANI when the reads/contigs are long enough. 

- skani can not classify short-reads. Use a taxonomic classifier such as kraken for this.
- skani can not compare *collections* of short-reads. Use Mash or sourmash for this.
- skani can not compute AAI for long-reads.

For small contigs or long-reads, here are some suggestions:

1. Make sure to use the `--qi` option for `skani search` or `skani dist` if your contigs/reads are all in one file. 
2. `skani dist` will be faster than `skani search`, since the bottleneck will be loading genomes into memory. 

For parameters:

1. The default marker size `-m` is set to 1000, so we take one marker per every 1000 k-mers. A good rule of thumb is that you want at least 20 markers on average, so set `-m` > avg_read_length / 20. 
2. Set `-c` to lower values, e.g. 60, for noisy-long reads (mean identity < 95). The longer + higher identity the reads, the higher `-c` can be.
3. skani currently loads the entire file into memory instead of processing one read at a time. Consider splitting large sets of reads. 
