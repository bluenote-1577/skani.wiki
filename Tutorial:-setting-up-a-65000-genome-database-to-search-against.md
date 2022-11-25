The following tutorial shows how to set up a large database for skani to search against. 

Requirements
* skani is installed and in PATH (i.e. typing `skani -h` works). See skani's README for how to install skani. 
* A decent internet connection; we'll be downloading a database of ~60 GB.
* Around ~120 GB total disk space for constructing a nucleotide database.

We will work with the [GTDB](https://gtdb.ecogenomic.org/) database, a large database with > 60,000 genomes. 

### 1. Download the GTDB database and unzip it. 

The database is ~60 GB compressed, so this may take a while to download and unzip.

```
wget https://data.gtdb.ecogenomic.org/releases/release207/207.0/genomic_files_reps/gtdb_genomes_reps_r207.tar.gz
tar -xf gtdb_genomes_reps_r207.tar.gz
```

### 2. Preprocess the files so skani can index the database. 

The gtdb database is formatted in a special way. In order to process the reference genome files inside the gtdb folder, we have
to do a bit of work. We can run the following to collect all genomes locations into a file called `gtdb_file_names.txt`.

``` 
find gtdb_genomes_reps_r207/ | grep .fna > gtdb_file_names.txt
```

### 3. Use `skani sketch` to index the database. 

For nucleotide identity (ANI), use 

```
skani sketch -l gtdb_file_names.txt -o gtdb_skani_database_ani -t 20
```
where I am using `-t 20` for 20 threads, but feel free to use less if your workstation is limited. 

**NOTE AND WARNING**: For amino acid identity (AAI) instead, use 
```
skani sketch -l gtdb_file_names.txt -o gtdb_skani_database_aai -t 20 --aai
```
- **WARNING**: AAI takes longer to index and the index files are much larger (> 450 GB total), so consider using a smaller database instead for AAI.

### 4. Use `skani search` for low-memory and ultra-fast search

The database is now available at gtdb_skani_database_ani (or gtdb_skani_database_aai). Let's try searching against it.

First, we'll download an E. coli K12 genome

```
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
```

Now we can simply search against the database using

```
skani search GCF_000005845.2_ASM584v2_genomic.fna.gz -d gtdb_skani_database_ani
```

and you should see the results output like

```
Ref_file	Query_file	ANI	Align_fraction_query	Align_fraction_reference	ANI_95_percentile	ANI_5_percentile	Ref_name	Query_name
/home/jshaw/scratch/DATABASES/release207_v2/fastani/database/GCF/003/697/165/GCF_003697165.2_genomic.fna.gz	GCF_000005845.2_ASM584v2_genomic.fna.gz	0.9699	0.9116	0.8404	0.9677	0.9722	NZ_CP033092.2 Escherichia coli DSM 30083 = JCM 1649 = ATCC 11775 chromosome, complete genome	NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
...
```

The output is sorted by closest reference to the query, so the closest E. coli genome in the database is given by the first line. Each column of the output gives some information. The name of the reference organism is given by the second last column, which is E. coli DSM 30083. The columns

```
ANI	Align_fraction_query	Align_fraction_reference
0.9699	0.9116	0.8404
```

tell us that the ANI between these two genomes are 96.99%, the query E. coli had 91.16% of its genome aligned, the reference genome had 84.04% of its genome aligned. 

This only took ~6 seconds for my system and 4.7 GB of memory:

```
Command being timed: "skani search GCF_000005845.2_ASM584v2_genomic.fna.gz -d gtdb_skani_database_ani -t 1"
User time (seconds): 4.84
System time (seconds): 1.26
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0:06.11
...
Maximum resident set size (kbytes): 4694372
```

and that's it!

### File input output formats

To redirect the outputs to a file, simply do 
```
skani search GCF_000005845.2_ASM584v2_genomic.fna.gz -d gtdb_skani_database_ani > results_file.tsv
```

instead. To query multiple genomes, do

```
skani search genome1.fa genome2.fa genome2.fa ... -d gtdb_skani_database_ani
```

or with a file where every genome file's location is listed on a file:
```
skani search --ql list_of_genomes.txt -d gtdb_skani_database_ani
```


