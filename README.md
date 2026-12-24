# AGXX_rna_seq_project-
Reproducing a study investigating AGXX stress response on Staphylococcus aureus

## RNA-seq read mapping

Paired-end RNA-seq reads from six samples (ERR2713020–ERR2713025)
were aligned to the *Staphylococcus aureus* USA300_TCH1516
chromosome (NCBI accession CP000730).

### Software
- Bowtie2 v2.5.4 for paired-end read alignment.
- SAMtools v1.23.1 for coordinate sorting and BAM conversion.

### Workflow
The reference genome was indexed using Bowtie2. Paired-end reads were aligned using default settings. SAM output
was piped directly into `samtools sort` to generate BAM files.

The mapping script is available in `scripts/mapping.sh`. Bowtie2 alignment logs are available in `results/mapping_logs/`.

### Overall alignment rates

| Sample | Overall alignment rate |
|---|---:|
| ERR2713020 | 92.22% |
| ERR2713021 | 92.45% |
| ERR2713022 | 91.12% |
| ERR2713023 | 92.84% |
| ERR2713024 | 79.78% |
| ERR2713025 | 84.13% |
E0F

## Differential expression analysis 
Differential expression analysis was performed between control and AGXX-treated samples across three biological replicates per group. 

### Software 
- featureCounts program v2.0.6 in subread package 
- Bioconductor DESeq2 package (v1.52.0) in R (v4.6.1). 

### Workflow 
The counts data for paired-end reads in BAM files was created using the featureCounts program in bash. This file was then cleaned in R. The DeSeq2 package was then used for differential expression analysis. 

### Files 
-  The counts file, `counts.txt`, and a file summarising the counts data, `counts.txt.summary`, is available in `results/counts_results`.
-  The differential expression analysis results are available in `results/differential_expression_results`. 

## Gene annotation 
Genes from differential expression analysis were annotated using multiple sources. This included using the reference genome file (CP000730.gff) for gene symbol and function annotation, and the RegPrecise database and Mäder et al., (2016) data for operon and regulon annotation. In addition to this, AureoWiki was used for SACOL annotation and for orthologue mapping. 

### Sources 
- CP000730.gff file 
- RegPrecise database (v3.2)
- Mäder et al., (2016) paper
- AureoWiki

### Workflow 
Gene symbol and function annotations were derived from `reference_genome/CP000730.gff` file and organised. Operon and regulon annotations were derived from the reference strain - Staphylococcus aureus subsp. aureus N315 - in the RegPrecise database and organised. Also, operon and regulon annotations were derived from the Mäder et al., (2016) paper and organised. The RegPrecise and Mäder annotations were combined and operons and regulons were extracted. Gene symbol, COL-numbers (from AureoWiki), function, operon and regulon annotations were joined with results obtained from differential expression analysis. 


### Files 
- The annotated differential expression results `deseq2_results_annotated.xlsx` is available in `results/differential_expression_results`. 


## Figure preparation

Two figures were created in R to visualise differential expression results and illustrate the transcriptomic response to AGXX® exposure. Figure 2 uses `AGXX_table_s1.xlsx`, while Figure 3 uses `deseq2_results_annotated.xlsx`.

### Software

- R 4.6.1 for data processing and visualisation.
- tidyverse (including ggplot2 and dplyr) and readxl for data handling and plotting in Figure 2.
- ggrepel for gene label placement in Figure 2.
- WeightedTreemaps 0.1.4 for the weighted Voronoi treemap in Figure 3.

### Input data

- `data/agxx_study_data/AGXX_table_s1.xlsx` – Source data for Figure 2.
- `results/differential_expression_results/deseq2_results_annotated.xlsx` – Annotated DESeq2 results used for Figure 3.

### Workflow

**Figure 2 – MA plot**

Figure 2 presents the relationship between mean expression (A-value) and log₂ fold change (M-value). The plot highlights selected significantly differentially expressed genes and their associated regulatory groups. Gene labels identify selected genes of interest.

**Figure 3 – Weighted Voronoi treemap**

Figure 3 visualises expression changes across annotated regulons. The area of each cell represents the absolute magnitude of log₂ fold change, while its colour indicates the direction and magnitude of expression change. Red represents upregulation and blue represents downregulation.

The accompanying summary and audit files document the annotations and decisions used in preparing the treemap.

### Files

All figure-related files are stored in `results/figures/`.

**Figures**

- `Figure2_MAplot.png` – MA plot in PNG format.
- `Figure2_MAplot.pdf` – MA plot in PDF format.
- `figure3_RWeightedTreemaps.png` – Weighted Voronoi treemap in PNG format.
- `figure3_RWeightedTreemaps.pdf` – Weighted Voronoi treemap in PDF format.

**Figure documentation**

- `Figure 2.docx` – Figure 2 and its accompanying legend.
- `Figure 3.docx` – Figure 3 and its accompanying legend.

**Supporting files**

- `audit_focus_review.csv` – Supporting review file for selected annotations.
- `audit_highAbsM_review.csv` – Supporting review file for entries with large absolute M-values.
- `regulon_resolution_audit_R.csv` – Record of regulon annotation decisions.
- `regulon_summary_R.csv` – Summary of regulon annotations.
- `treemap_deg_table_R.csv` – Data table associated with the treemap.

