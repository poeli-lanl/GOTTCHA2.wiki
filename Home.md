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
- extract (.extract[TAXID].fastq) - Extracted reads for a specific taxon.

#### Summary and full reports

A full GOTTCHA2 report has 18 columns in tab-delimited format. The summary report is a brief version that has the first 10 columns and qualified taxonomies. The report lists profiling results at taxonomic rank breakdown from superkingdom to strain, following by other information listed below. The rollup depth of coverage (ROLLUP_DOC) is used to calculate relative abundance (column 10) by default.

| COLUMN | NAME                  | DESCRIPTION                                                                | NOTE                                                       |
|--------|-----------------------|----------------------------------------------------------------------------|------------------------------------------------------------|
| 1      | LEVEL                 | Taxonomic rank                                                             |                                                            |
| 2      | NAME                  | Taxonomic name                                                             |                                                            |
| 3      | TAXID                 | Taxonomic ID                                                               |                                                            |
| 4      | READ_COUNT            | Number of mapped reads                                                     |                                                            |
| 5      | TOTAL_BP_MAPPED       | Total bases of mapped reads                                                |                                                            |
| 6      | TOTAL_BP_MISMATCH     | Total mismatch bases of mapped reads                                       |                                                            |
| 7      | LINEAR_LEN         | Number of non-overlapping bases covering the signatures                    |                                                            |
| 8      | LINEAR_DOC            | Linear depth-of-coverage                                                   | = TOTAL_BP_MAPPED / LINEAR_LENGTH                          |
| 9      | ROLLUP_DOC            | Rollup depth-of-coverage                                                   | = ∑ DOC of sub-level                                       |
| 10     | REL_ABUNDANCE         | Relative abundance (normalized abundance)                                  | = ABUNDANCE / ∑ ABUNDANCE of given level                   |
| 11     | LINEAR_COV            | Proportion of covered signatures to total signatures of mapped organism(s) | = LINEAR_LENGTH / SIG_LENGTH_TOL                           |
| 12     | LINEAR_COV_MAPPED_SIG | Proportion of covered signatures to mapped signatures                      | = LINEAR_LENGTH / SIG_LENGTH_MAPPED                        |
| 13     | BEST_LINEAR_COV       | Best linear coverage of corresponding taxons                               |                                                            |
| 14     | MAPPED_SIG_LENGTH     | Length of signatures of mapped signature fragment                                                  |                          |
| 15     | TOL_SIG_LENGTH        | Length of all signatures in mapped organism(s)                             |                                                            |
| 16     | ABUNDANCE             | abundance of the taxon                                                     | value of either ROLLUP_DOC, READ_COUNT or TOTAL_BP_MAPPED  |
| 17     | ZSCORE                | Estimated Z-score of depth of coverage of the mapped region                |                                                            |
| 18     | NOTE                  | Only note the reason for being filtered out                                |                                                            |

-------------------------------------------------------------------
## USAGE

```
usage: gottcha2.py [-h] [-i [FASTQ] [[FASTQ] ...]] [-s [SAMFILE]] [-d [MINIMAP2_INDEX]] [-l [LEVEL]] [-ti [FILE]] [-np] [-pm <INT>] [-e [TAXID]] [-fm [STR]] [-r [FIELD]] [-t <INT>] [-o [DIR]] [-p <STR>]
                   [-xm <STR>] [-mc <FLOAT>] [-mr <INT>] [-ml <INT>] [-mz <FLOAT>] [-mf <FLOAT>] [-nc] [-c] [-v] [--silent] [--debug]

Genomic Origin Through Taxonomic CHAllenge (GOTTCHA) is an annotation-independent and signature-based metagenomic taxonomic profiling tool that has significantly smaller FDR than other profiling tools. This
program is a wrapper to map input reads to pre-computed signature databases using minimap2 and/or to profile mapped reads in SAM format.

options:
  -h, --help            show this help message and exit
  -i [FASTQ] [[FASTQ] ...], --input [FASTQ] [[FASTQ] ...]
                        Input one or multiple FASTQ/FASTA file(s). Use space to separate multiple input files.
  -s [SAMFILE], --sam [SAMFILE]
                        Specify the input SAM file. Use '-' for standard input.
  -d [GOTTCHA2_db], --database [GOTTCHA2_db]
                        The path and prefix of the GOTTCHA2 database.
  -l [LEVEL], --dbLevel [LEVEL]
                        Specify the taxonomic level of the input database. You can choose one rank from "superkingdom", "phylum", "class", "order",
                        "family", "genus", "species" and "strain". The value will be auto-detected if the input database ended with levels (e.g.
                        GOTTCHA_db.species).
  -ti [PATH], --taxInfo [PATH]
                        Specify the path to the taxonomy information directory or file. The program will attempt to locate a matching .tax.tsv file
                        for the specified database. If it cannot find one, it will use the ‘taxonomy_db’ directory located in the same directory as
                        the executable by default.
  -np, --nanopore       Adjust options for Nanopore reads. It will overwrite the other options to '-xm map-ont -mr 1 -mf 0 -mz 0'.
  -pm <INT>, --mismatch <INT>
                        Mismatch penalty for the aligner. [default: 10]
  -e [TAXON[,TAXON2, TAXON3...]] or [@FILE], --extract [TAXON[,TAXON2, TAXON3...]] or [@FILE]
                        Extract reads mapping to specific TAXIDs. Either comma-separated list or filename with one taxid per line. Examples: -e
                        "1234,5678" or -e @taxids.txt [default: None]
  -fm [STR], --format [STR]
                        Format of the results; available options include tsv, csv or biom. [default: tsv]
  -r [FIELD], --relAbu [FIELD]
                        The field will be used to calculate relative abundance. You can specify one of the following fields: "LINEAR_LENGTH",
                        "TOTAL_BP_MAPPED", "READ_COUNT" and "LINEAR_DOC". [default: ROLLUP_DOC]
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
  -nc, --noCutoff       Remove all cutoffs. This option is equivalent to use. [-mc 0 -mr 0 -ml 0 -mf 0 -mz 0]
  -sm, --skipRemoveMultiple
                        This option can be use to skip the step to removal of multiple hits If you are sure there are no multiple hits for the same
                        reads in the SAM file.
  -c, --stdout          Write on standard output.
  -v, --version         Print version number.
  --silent              Disable all messages.
  --verbose             Provide verbose messages.
  --debug               Debug mode. Provide verbose running messages and keep all temporary files.
```


```
usage: pull_database.py [-h] [-u URL] [-r RANK]

This script will pull the latest version of the Gottcha2 database.

optional arguments:
  -h, --help            show this help message and exit
  -u URL, --url URL     specify a URL to pull from (will override the default)
  -r RANK, --rank RANK  taxonomic rank of the database (superkingdom, phylum, class, order, famiily, genus, species)
```