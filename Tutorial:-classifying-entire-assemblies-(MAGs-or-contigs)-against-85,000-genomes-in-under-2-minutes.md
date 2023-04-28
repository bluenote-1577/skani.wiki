### This is a continuation of the tutorial: [Tutorial: setting up the GTDB genome database to search against](https://github.com/bluenote-1577/skani/wiki/Tutorial:-setting-up-the-GTDB-genome-database-to-search-against). Please complete that first before doing this one. 

Requirements
* skani is installed and in PATH (i.e. typing `skani -h` works). See skani's README for how to install skani. 
* [Tutorial: setting up the GTDB genome database to search against](https://github.com/bluenote-1577/skani/wiki/Tutorial:-setting-up-the-GTDB-genome-database-to-search-against) is completed. That is, the GTDB database is indexed and ready to be searched.

What we will do
* see how skani can classify **contigs** and MAGs against the GTDB database in minutes using the `search` command, 
* discuss how skani can output interesting information beyond just classification. 

## Use case 1: MAG classification 

We already saw an example of this in [Tutorial: setting up the GTDB genome database to search against](https://github.com/bluenote-1577/skani/wiki/Tutorial:-setting-up-the-GTDB-genome-database-to-search-against). This time, if you want to classify multiple MAGs from a metagenomic assembly pipeline, simply run

`skani search my_mag_folder/* -d gtdb_skani_database_ani -o results_file.txt -t 10`

The `search` command can take multiple genomes at once, or even a list of genomes. See `skani search -h`.

This will search each MAG in `my_mag_folder` against the GTDB database we've obtained (using 10 threads), with the same output format as previously discussed. Using standard guidelines, if the best match to your MAG has > 95% ANI, then your MAG can be assigned to this species. 

This workflow is magnitudes faster than [GTDB-tk](https://github.com/Ecogenomics/GTDBTk), the official classification for GTDB. However, GTDB-tk is much more sensitive **if your assembled genome has no direct species representative in the database**. Furthermore, skani does not put the genome on a tree. 

### Summary 

skani works great if you want to classify MAGs that are well-characterized quickly, but does not work as well for novel genomes (< 80% ANI). 

## Use case 2: metagenomic assembly contig classification

If you have a metagenomic assembly that is unbinned, you can still classify the **contigs** in the assembly *as long as the contigs are long enough*. Try [GTDB-tk](https://github.com/Ecogenomics/GTDBTk) instead for novel genomes. 

"Long enough" depends on the exact parameters specified by skani, see [the advanced guide](https://github.com/bluenote-1577/skani/wiki/skani-advanced-usage-guide#ani-calculations-for-small-genomesreads) for how to choose parameters. By default, > 10kb seems okay for species level (> 95% ANI) classification. 

### Comparing contigs against a large database

As an example, I ran metaFlye on a public human gut nanopore sample (accession ERR7625404). The assembly is [available here](https://www.dropbox.com/s/ci70b8xdni942x9/ERR7625404_assembly.fasta?dl=0). 

To classify your contigs, run

`skani search --qi ERR7625404_assembly.fasta -d gtdb_skani_database_ani -o results_file.txt -t 10`

making sure to use the `--qi` option, which searches individual contigs. The output is *slightly different than before*:

```sh
Ref_file        Query_file      ANI     Align_fraction_ref      Align_fraction_query    Ref_name        Query_name
gtdb_genomes_reps_r207/GCF/000/172/175/GCF_000172175.1_genomic.fna.gz   assembly.fasta  98.20   0.04    94.54   NZ_ABJL02000008.1 Bacteroides intestinalis DSM 17393 B_intestinalis-2.0.1_Cont607, whole genome shotgun sequence        contig_10
gtdb_genomes_reps_r207/GCF/000/382/445/GCF_000382445.1_genomic.fna.gz   assembly.fasta  97.48   1.68    68.69   NZ_KB905472.1 Bacteroides massiliensis B84634 = Timone 84634 = DSM 17679 = JCM 13223 strain DSM 17679 aczJl-supercont1.1, whole genome shotgun sequence contig_100
gtdb_genomes_reps_r207/GCF/013/618/865/GCF_013618865.1_genomic.fna.gz   assembly.fasta  93.40   0.77    31.03   NZ_JABSOE010000001.1 Bacteroides sp. AGMB03916 AGMB03916-1, whole genome shotgun sequence       contig_100
gtdb_genomes_reps_r207/GCA/002/493/165/GCA_002493165.1_genomic.fna.gz   assembly.fasta  91.00   1.48    49.67   DKXW01000066.1 TPA_asm: Bacteroides sp. UBA7116 UBA7116_contig_10680, whole genome shotgun sequence     contig_100
gtdb_genomes_reps_r207/GCA/902/363/135/GCA_902363135.1_genomic.fna.gz   assembly.fasta  95.79   2.12    89.79   CABIZF010000001.1 Lachnospiraceae bacterium isolate MGYG-HGUT-00092 genome assembly, contig: .20287_6_63.1, whole genome shotgun sequence       contig_1001
gtdb_genomes_reps_r207/GCA/009/929/715/GCA_009929715.1_genomic.fna.gz   assembly.fasta  99.11   0.59    17.24   RZZX01000132.1 Bacteroidia bacterium isolate INTA.CYC.015 contig-100_10062, whole genome shotgun sequence       contig_1002
gtdb_genomes_reps_r207/GCF/001/314/995/GCF_001314995.1_genomic.fna.gz   assembly.fasta  98.43   1.47    81.59   NZ_CP012938.1 Bacteroides ovatus strain ATCC 8483 chromosome, complete genome   contig_1002
gtdb_genomes_reps_r207/GCA/900/555/635/GCA_900555635.1_genomic.fna.gz   assembly.fasta  98.10   0.36    18.28   USLU01000001.1 uncultured Bacteroides sp. isolate UMGS1845 genome assembly, contig: NODE_7_length_223807_cov_5.96235, whole genome shotgun sequence     contig_1002
gtdb_genomes_reps_r207/GCA/900/557/355/GCA_900557355.1_genomic.fna.gz   assembly.fasta  95.75   0.26    15.85   USSR01000001.1 uncultured Bacteroides sp. isolate UMGS2042 genome assembly, contig: NODE_106_length_50009_cov_3.54108, whole genome shotgun sequence    contig_1002
```

This time, the `query_file` is always the same this time, because we only have one input file. The contig is shown in the last column under `Query_name`. 

### Interesting results given by aligned fraction information

Notice the contig_1002 in the above list (last 4 entries). It has 

1. 99.11 ANI to `RZZX01000132.1 Bacteroidia bacterium isolate`, but only 17.24% of the genome is mapped. 
2. 98.43 ANI to `NZ_CP012938.1 Bacteroides ovatus strain ATCC 8483`, a different Bacteroides genome, but 81.59% of the genome is mapped.
3. 98.10 ANI to `SLU01000001.1 uncultured Bacteroides sp. isolate UMGS1845 genome assembly`, and only 15.85% of the genome is mapped.

This contig is > 100kb long, so this is a non-trivial amount of mapping to all 3 genomes. We can make a guess as to what's going on here:

1. Some sort of recombination between the two Bacteroides organisms in the sample
2. A long mobile element 
3. A misassembly by metaFlye caused a chimeric contig 

All three of these Bacteroides genomes has < 75% ANI with respect to each other (as given by BLAST-based ANI). Without further investigation, 2. seems likely as 17.24% and 15.85% are suspiciously similar. To further investigate, one could look at how perform a base-level alignment using something like minimap2, but this example shows how skani's aligned fraction output can be extremely useful. 

### Runtime 

Here is the full command:

```
Command being timed: "skani search --qi ERR7625404_assembly.fasta -d gtdb_skani_database_ani/ -o results_file.txt -t 10"
	User time (seconds): 365.46
	System time (seconds): 12.83
	Percent of CPU this job got: 431%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 1:27.68
	Average shared text size (kbytes): 0
	Average unshared data size (kbytes): 0
	Average stack size (kbytes): 0
	Average total size (kbytes): 0
	Maximum resident set size (kbytes): 13660184
```

This took around about 1 minute and 30 seconds and 14 GB of ram (searching contigs takes slightly more RAM because of differences how skani does indexing) to classify **3700 contigs**. Pretty fast! But beware the classification is limited by contig length and genomic distance, so classifying very small contigs below the species level is not possible. 

In this example, of the ~3700 contigs, 3088 of them had a classification against the GTDB-database (version 207). This will be worse for short-read assemblies and for samples that are not as well characterized (this assembly was human gut; very well characterized). 

### Summary
skani is able to compare contigs against against > 65,000 genomes at the species level in under 2 minutes. Genus level classification may be possible for longer contigs. 