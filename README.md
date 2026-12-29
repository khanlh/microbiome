# 16S Amplicon Analysis using Nextflow Pipeline


- This pipeline performs **16S rRNA amplicon metagenomic analysis** using **Nextflow + Docker**.  
- It covers all steps from raw FASTQ data to ASV tables and taxonomic classification with QIIME2.  
- Goal: to provide a reproducible, lightweight, and easy-to-deploy microbiome analysis workflow.
- Example datasets used in this pipeline are from [Zhou et al., 2024]  
      https://journals.asm.org/doi/epdf/10.1128/spectrum.00965-24

---

## Run pipeline
   
```bash
nextflow run main_3.nf \
  --reads '/path/to/fastq/*_{1,2}.fastq.gz' \
  --db_dir /absolute/path/to/db \
  --database /db/Greengenes/gg_13_8_otus/gg13_8_classifier.qza
```

- `--reads`: paired FASTQ files, quoted (default: `US/fastq_files/`, where `US/download_data.sh` puts them when run inside `US/`)
- `--db_dir`: folder with the classifier, mounted as `/db` (default: `db/` in this repository)
- `--database`: path of the classifier inside the container, starting with `/db`

`manifest.csv` uses `$PWD`, so run QIIME2 from the root of this repository when importing with it.

## Workflow

**Main steps:**

 1. **FASTQC**– Quality control of raw reads.  
 2. **TRIMMOMATIC** – Adapter trimming and low-quality read filtering.  
 3. **DADA2** – Construct Amplicon Sequence Variant (ASV) tables and remove chimeras.  
 4. **FASTA_FIX** – Standardize FASTA headers (e.g., `seq1`, `seq2`, …).  
 5. **QIIME2** – Import data, build FeatureTable, and perform taxonomic classification using a classifier (Greengenes or SILVA).

**Pipeline diagram:**

          FASTQC─> TRIMMOMATIC ─> DADA2 ─> FASTA_FIX ─> QIIME2
      (optional)FASTQC <─┘

## Requirements

- [Nextflow](https://www.nextflow.io/)
- [Docker](https://www.docker.com/)   
- QIIME2 classifier database (`gg_13_8_classifier.qza` or `silva-138-99-nb-classifier.qza`)

## Output

<img width="440" height="444" alt="Screenshot 2025-09-16 at 09 20 50" src="https://github.com/user-attachments/assets/0d0023b6-ce11-4252-8c40-035df8898d37" />
     
## References
- Bolger AM, et al. (2014). _Trimmomatic: a flexible trimmer for Illumina sequence data._
- Bolyen E, et al. (2019). _QIIME 2: Reproducible, interactive, scalable, and extensible microbiome data science._
- Callahan BJ, et al. (2016). _DADA2: High-resolution sample inference from Illumina amplicon data._
- Zhou Q, et al. (2024). _Integrating short- and full-length 16S rRNA gene sequencing to elucidate microbiome profiles in Pacific white shrimp(Litopenaeus vannamei) ponds_


###  Normalize Input by Sequencing Depth (Rarefaction)

> **Important:** This pipeline **does not currently include** a normalization step such as rarefaction. However, it is **strongly recommended** to normalize your feature table before performing any diversity analysis or taxonomic comparisons, to account for differences in sequencing depth across samples.

After the pipeline finishes denoising with DADA2 and produces `<sample>_table.qza`, you should manually normalize the table using QIIME2 or another appropriate tool.

---


#### Recommended Method: Rarefaction

Rarefaction randomly subsamples each sample to the same sequencing depth, ensuring fair comparisons between samples.



You can perform rarefaction using QIIME2 with the following command:

```bash
qiime feature-table rarefy \
  --i-table table.qza \
  --p-sampling-depth 10000 \
  --o-rarefied-table table_rarefied.qza


