[![logo](https://gottcha2.readthedocs.io/en/latest/_images/gottcha_icon.png)](https://gottcha2.readthedocs.io/en/latest/_images/gottcha_icon.png)

# Genomic Origin Through Taxonomic CHAllenge (GOTTCHA)

GOTTCHA is an application of a novel, gene-independent and signature-based metagenomic taxonomic profiling
method with significantly smaller false discovery rates (FDR) that is laptop deployable. Our algorithm was
tested and validated on twenty synthetic and mock datasets ranging in community composition and complexity,
was applied successfully to data generated from spiked environmental and clinical samples, and robustly
demonstrates superior performance compared with other available tools.

GOTTCHAv2 is currently under development in BETA stage. Pre-built databases for v1 are incompatible with v2.

-------------------------------------------------------------------
## DEPENDENCIES

GOTTCHA2 profiler is written in Python3 and leverage minimap2 to map reads to signature sequences. In order to run GOTTCHA2 correctly, your system requires to have following dependencies installed correctly. The YAML file for Conda environment can be found in `environment.yml`.

- Python 3.6+
- minimap2 2.17+
- pandas
- samtools

-------------------------------------------------------------------
## INSTALLATION

1. Install the package:

        via conda `conda install -c bioconda gottcha2`

        OR

        Download or git clone GOTTCHA2 from this repository and run `pip install .`

3. Download the latest version of the GOTTCHA2 database. (This step may take some time)

        https://ref-db.edgebioinformatics.org/gottcha2/RefSeq-r220/

4. Run GOTTCHA2:
        
        $ gottcha2.py -d RefSeq-r220_BAVxH-cg/gottcha_db.species.fna -t 8 -i <FASTQ>
        
        OR
        
        $ gottcha2 profile -d RefSeq-r220_BAVxH-cg/gottcha_db.species.fna -t 8 -i <FASTQ>

-------------------------------------------------------------------

## PROFILING

GOTTCHA2 can be used in various profiling scenarios based on your sequencing technology and analysis requirements. Below are some common use cases along with command examples.

### Standard Profiling (Illumina Reads)

For standard short reads from Illumina sequencing, you can use the following command:
```
$ gottcha2.py -d gottcha_db.species.fna -t 8 -i sample.1.fastq.gz sample.2.fastq.gz
```

> GOTTCHA2 uses minimap2 to map reads to signature sequences. If users provide paired-end reads, minimap2 attempts to map them as pairs. However, since signature fragments can be as short as 30 bp, all mapped reads are counted individually as single-end reads. For example, both the first and second mates of a paired-end read will be counted separately, contributing two reads to the profiler.
> 
> Command options:
> - `-d`: Path to the GOTTCHA2 database.
> - `-t`: Number of threads to use.
> - `-i`: Input FASTQ file(s); can accept gzipped files directly.

### Profiling with Nanopore Reads

To profile an ONT dataset (`sample.fastq.gz`) using 8 CPUs and a specified database:
```
$ gottcha2.py -d /path/to/gottcha_db.species.fna -t 8 -i sample.fastq.gz --nanopore
```

> The `--dbLevel` is automatically set to `species`, as indicated by the database name (`gottcha_db.[level].fna`). Results will be reported starting at this level, with data from more specific levels aggregated here.
> 
> Command options:
> - `-d`: Path to the GOTTCHA2 database for Minimap2 indexing.
> - `-t`: Number of CPUs to use.
> - `-i`: Input FASTQ file(s); can accept sequences in FASTA format as well.
> - `--nanopore`: Adjusts parameters for Nanopore reads, equivalent to `-xm map-ont -mr 1 -mf 0 -mz 0`.

### Profiling with a Previously Generated SAM File

To profile a previously run sample with new thresholds:
```
$ gottcha2.py -s sample.gottcha_species.sam -d /path/to/gottcha_db.species.fna -mz 0 -t 8
```

> The SAM file output can be reused to skip the read-mapping step. Users can utilize it to adjust thresholds, extract reads, and perform other analyses. However, all `@` headers are not included in the SAM file.
>
> Command options:
> - `-s`: The SAM file from the previous run.
> - `-d`: Path/prefix to the Minimap2 index (.mmi) of the GOTTCHA2 database.
> - `-t`: Number of CPUs to use.

### Extracting Reads for Specific Taxon(s)

To extract reads mapping to a specific taxon (e.g., TAXID 666):
```
$ gottcha2.py -d gottcha_db.species.fna -t 8 -s sample.gottcha_species.sam -e 666
```

> GOTTCHA2 supports extracting multiple taxa simultaneously. Taxa can be specified using NCBI tax IDs or names, separated by commas (`,`) in a single string, or listed in a text file prefixed with an `@` symbol (e.g., `-e @taxa_list.txt`). For example, option `-e "666,562"` will extract reads mapped to "Vibrio cholerae" and "Escherichia coli". It's e`-e "Vibrio cholerae,Escherichia coli"` or `-e "666,Escherichia coli"`
>   
> Command options:
> - `-d`: Path to the GOTTCHA2 database.
> - `-t`: Number of CPUs to use.
> - `-s`: The SAM file from a previous run.

-------------------------------------------------------------------
## PROFILING THRESHOLDS

A set of empirical thresholds is applied by default for short reads and can be adjusted to suit various applications. At the genome level, these thresholds are used to decide whether the observed signatures should be aggregated and report at the target taxonomic level. For example, when a species-level database is used, valid reads that meet the threshold criteria are aggregated at the species level and subsequently summarized in a TSV file. It is important to note that because the method relies on species-level signatures, it is not designed to resolve strain-level differences; it simply associates the observed signatures with the corresponding genome. This approach ensures that only high-confidence genomic data contributes to the final species-level profile. All mapped genomes of signatures, regardless of filtering, are included in the full report (*.full.tsv), with a `NOTE` column that explains why a strain was not aggregated to a higher level. To disable these thresholds entirely, set their values to `0` or use the `-nc, --noCutoff` option.

Options/thresholds need to be adjusted while working with long reads. For example, Oxford Nanopore reads offer a `--nanopore` option that sets parameters to `-xm map-ont -mr 1 -mf 0 -mz 0`.

#### Threshold Parameters
`-mc <FLOAT>, --minCov <FLOAT>`
> Minimum proportion of signature bases covered required for a strain to be considered present. Default: 0.005 (0.5%).

`-mr <INT>, --minReads <INT>`
> Minimum number of mapped reads required for a strain to be considered present. Default: 3 reads.

`-ml <INT>, --minLen <INT>`
> Minimum number of signature bases covered required for a strain to be considered present. Default: 60 bp.

`-mz <FLOAT>, --maxZscore <FLOAT>`
> Maximum estimated z-score for the depth of the mapped region. This threshold helps determine if mapped reads are concentrated in a short region (indicating stacking) or spread across the signature. Higher values indicate more stacking. Default: 30.

`-mf <FLOAT>, --matchFactor <FLOAT>`
> Minimum proportion of alignment for signature fragments (which can be as short as 30 bp) to be considered a valid match, reducing the chance of random matches. Default: 0.5.


-------------------------------------------------------------------
## RESULT

GOTTCHA2 can output the profiling results in either CSV, TSV or BIOM format.
- summary (.tsv or .csv) - A summary of profiling results (10 columns) in taxonomic ranks breakdown
- full (.tsv or .csv) - A full profiling results including unfiltered profiling results and additional columns
- lineage (.lineage.tsv or .lineage.tsv) - output lineage and abundance of the profiled taxon per line
- extract (.extract.fastq) - Extracted reads

### GOTTCHA2 Full Report Fields

The GOTTCHA2 full report contains detailed information about the taxonomic profiling results. This document describes all 26 columns in the full report.

| Field Name             | Description                                                                                                                 |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| LEVEL                  | Taxonomic level (major levels from superkingdom to strain)                                                                  |
| NAME                   | Name of the taxon                                                                                                           |
| TAXID                  | NCBI Taxonomy ID                                                                                                            |
| READ_COUNT             | Number of reads mapped to this taxon                                                                                        |
| TOTAL_BP_MAPPED        | Total number of base pairs mapped to this taxon’s signatures                                                                |
| SNI_SCORE              | Signature Nucleotide Identity (SNI) score estimated from mapped signatures (default 0.95 for species, 0.99 for strains)     |
| COVERED_SIG_LEN        | Total length of mapped signature regions (formerly “linear coverage”)                                                       |
| BEST_SIG_COV           | Highest signature coverage observed (SIG_COV) at strain level                                                               |
| DEPTH                  | Depth of coverage (TOTAL_BP_MAPPED / TOTAL_SIG_LEN)                                                                         |
| REL_ABUNDANCE          | Relative abundance calculated using the specified abundance field (default: DEPTH)                                          |
| PARENT_NAME            | Name of the parent taxon                                                                                                    |
| PARENT_TAXID           | NCBI Taxonomy ID of the parent taxon                                                                                        |
| TOTAL_READ_LEN         | Total length of the mapped reads                                                                                            |
| READ_IDT               | Mapping identity (commonly (TOTAL_BP_MAPPED − TOTAL_BP_MISMATCH) / TOTAL_READ_LEN; may also account for indels if reported) |
| TOTAL_BP_MISMATCH      | Total number of base-pair mismatches in the alignments                                                                      |
| TOTAL_BP_INDEL         | Total number of base pairs involved in insertions/deletions (indels) in the alignments                                      |
| SNI_NAIVE              | “Naive” SNI estimate (unadjusted identity estimate, as reported by the tool)                                                |
| SNI_CI95_LH            | 95% confidence interval bounds for SNI (low/high, as reported)                                                              |
| SIG_COV                | Signature coverage (COVERED_SIG_LEN / TOTAL_SIG_LEN)                                                                        |
| MAPPED_SIG_LEN         | Total length of signature fragments that had at least one read mapped                                                       |
| TOTAL_SIG_LEN          | Total length of all signature sequences for this taxon                                                                      |
| COVERED_SIG_DEPTH      | Depth over covered regions only (TOTAL_BP_MAPPED / COVERED_SIG_LEN)                                                         |
| COVERED_MAPPED_SIG_COV | Ratio of covered signature length to mapped signature length (COVERED_SIG_LEN / MAPPED_SIG_LEN)                             |
| ZSCORE                 | Estimated Z-score for depth distribution (coverage uniformity indicator; lower is better)                                   |
| GENOMIC_CONTENT_EST    | Estimated genomic content scaled by genome size (commonly TOTAL_BP_MAPPED / TOTAL_SIG_LEN × GENOME_SIZE)                    |
| ABUNDANCE              | Raw abundance value (from the specified column used for REL_ABUNDANCE calculation)                                          |
| REL_ABUNDANCE_DEPTH    | Relative abundance calculated using depth of coverage                                                                       |
| REL_ABUNDANCE_GC       | Relative abundance calculated using genomic content estimate                                                                |
| SIG_LEVEL              | Taxonomic level of the signatures used for mapping                                                                          |
| GENOME_COUNT           | Number of reference genomes rolled up into this taxon                                                                       |
| GENOME_SIZE            | Combined size of the original genomes for this taxon                                                                        |
| NOTE                   | Additional information, including reasons for filtering if applicable                                                       |

### Notes About Specific Fields

- **BEST_SIG_COV**: This value is compared against the minimum signature coverage threshold (`--minCov`).
- **READ_COUNT**: This value is compared against the minimum read count threshold (`--minReads`).
- **COVERED_SIG_LEN**: This value is compared against the minimum signature length threshold (`--minLen`).
- **ZSCORE**: This value is compared against the maximum Z-score threshold (`--maxZscore`). A high Z-score indicates uneven coverage which might suggest biased mapping.
- **REL_ABUNDANCE**: The column used for this calculation can be specified with the `--relAbu` option. Valid options are DEPTH, READ_COUNT, or GENOMIC_CONTENT_ADJ.
- **NOTE**: This field will contain reasons why a taxon was filtered out if it didn't meet the specified thresholds.

-------------------------------------------------------------------
## USAGE

```
gottcha2.py --help
usage: gottcha2.py [-h] [-i [FASTQ] [[FASTQ] ...]] [-s [SAMFILE]] [-d [GOTTCHA2_db]] [-l [LEVEL]] [-ti [PATH]] [-np] [-pm <INT>] [-e TAXON[,TAXON2,...]] [-ef] [-eo] [-fm [STR]] [-r [FIELD]] [-t <INT>] [-o [DIR]] [-p <STR>] [-xm <STR>] [-mc <FLOAT>] [-mr <INT>] [-ml <INT>] [-mz <FLOAT>]
                   [-mf <FLOAT>] [-nc] [-a [FILE]] [-rm {yes,no,auto}] [-c] [-v] [--silent] [--verbose] [--debug]

Genomic Origin Through Taxonomic CHAllenge (GOTTCHA) is an annotation-independent and signature-based metagenomic taxonomic profiling tool that has significantly smaller FDR than other profiling tools. This program is a wrapper to map input reads to pre-computed signature databases using
minimap2 and/or to profile mapped reads in SAM format. (VERSION: 2.1.9.1)

options:
  -h, --help            show this help message and exit
  -i [FASTQ] [[FASTQ] ...], --input [FASTQ] [[FASTQ] ...]
                        Input one or multiple FASTQ/FASTA file(s). Use space to separate multiple input files.
  -s [SAMFILE], --sam [SAMFILE]
                        Specify the input SAM file. Use '-' for standard input.
  -d [GOTTCHA2_db], --database [GOTTCHA2_db]
                        The path and prefix of the GOTTCHA2 database.
  -l [LEVEL], --dbLevel [LEVEL]
                        Specify the taxonomic level of the input database. You can choose one rank from "superkingdom", "phylum", "class", "order", "family", "genus", "species" and "strain". The value will be auto-detected if the input database ended with levels (e.g. GOTTCHA_db.species).
  -ti [PATH], --taxInfo [PATH]
                        Specify the path to the taxonomy information directory or file. The program will attempt to locate a matching .tax.tsv file for the specified database. If it cannot find one, it will use the ‘taxonomy_db’ directory located in the same directory as the executable by
                        default.
  -np, --nanopore       Adjust options for Nanopore reads. It will overwrite the other options to '-xm map-ont -mr 1 -mf 0 -mz 0'.
  -pm <INT>, --mismatch <INT>
                        Mismatch penalty for the aligner. [default: 10]
  -e TAXON[,TAXON2,...], --extract TAXON[,TAXON2,...]
                        Extract mapped reads for specific taxa to a FASTA or FASTQ file. You can specify taxa in one of the following ways: - Comma-separated list of taxon IDs: e.g., -e '1234,5678' - File containing a list of taxon IDs (one per line): e.g., -e '@taxids.txt' - File with read
                        limits and format: e.g., -e '@taxids.txt:1000:fasta' This limits the number of reads extracted per taxon to <NUMBER> and outputs in <FORMAT> (fasta or fastq). Use 'all' to extract all matching taxa/reads. [default: None]
  -ef, --extractFullRef
                        Extract up to 20 sequences per reference from the SAM file and save them to a FASTA file. Equivalent to using: -e 'all:20:fasta'.
  -eo, --extractOnly    While --extract is specified, this option will only extract the reads and not perform any further processing of the SAM file.
  -fm [STR], --format [STR]
                        Format of the results; available options include tsv, csv or biom. [default: tsv]
  -r [FIELD], --relAbu [FIELD]
                        The field will be used to calculate relative abundance. You can specify one of the following fields: "COVERED_SIG_LEN", "TOTAL_BP_MAPPED", "READ_COUNT" and "COVERED_SIG_DEPTH". [default: AGG_DEPTH]
  -t <INT>, --threads <INT>
                        Number of threads [default: 1]
  -o [DIR], --outdir [DIR]
                        Output directory [default: .]
  -p <STR>, --prefix <STR>
                        Prefix of the output file [default: <INPUT_FILE_PREFIX>]
  -xm <STR>, --presetx <STR>
                        The preset option (-x) for minimap2. Default value 'sr' for short reads. [default: sr]
  -mc <FLOAT>, --minCov <FLOAT>
                        Minimum linear coverage to be considered valid in abundance calculation. [default: 0.005]
  -mr <INT>, --minReads <INT>
                        Minimum number of reads to be considered valid in abundance calculation. [default: 3]
  -ml <INT>, --minLen <INT>
                        Minimum unique length to be considered valid in abundance calculation. [default: 60]
  -mz <FLOAT>, --maxZscore <FLOAT>
                        Maximum estimated z-score for the depths of the mapped region. Set to 0 to disable. [default: 30]
  -mf <FLOAT>, --matchFactor <FLOAT>
                        Minimum fraction of the read or signature fragment required to be considered a valid match. [default: 0.5]
  -nc, --noCutoff       Remove all cutoffs. This option is equivalent to use [-mc 0 -mr 0 -ml 0 -mf 0 -mz 0]
  -a [FILE], --accExclusionList [FILE]
                        List of excluded accessions from the database (e.g. plasmid accessions).
  -rm {yes,no,auto}, --removeMultipleHits {yes,no,auto}
                        The multiple hit removal step is automatically enabled for sequence input files and disabled for SAM files. Users can explicitly control this behavior by specifying 'yes' or 'no' to force the step to be enabled or disabled. [default: auto]
  -c, --stdout          Write on standard output.
  -v, --version         Print version number.
  --silent              Disable all messages.
  --verbose             Provide verbose messages.
  --debug               Debug mode. Provide verbose running messages and keep all temporary files.
```