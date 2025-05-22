# Project Overview
This independent course project is part of the [Genome Analysis (1MB462)](https://www.uu.se/en/study/syllabus?query=45635) course at Uppsala University, conducted during the Spring semester of 2025.

The goal of this project is to explore and partially reproduce key analyses from the article "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses" by [Zhou et al. (2023)](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1271357/full). Utilizing the data and general methodology presented in the article, this project aims to reanalyze selected parts of the original pipeline. The entire process will be adapted to the project's scope and documented throughout this GitHub wiki.

## Paper Overview
Bryophytes, such as mosses, are early land plants known for their ability to survive under extreme environmental conditions. *Niphotrichum japonicum* is one such species, capable of withstanding heat and drought, which makes it a strong model for studying stress tolerance at the genetic level.

In this study, the authors generated a chromosome-level genome assembly of *N. japonicum* by combining Nanopore long-read sequencing, Illumina short-read polishing, and Hi-C scaffolding. They also carried out RNA sequencing under heat stress to examine gene expression changes. The analysis included genome annotation, comparative genomics, gene duplication studies, and differential expression analysis across different heat exposure time points.

The researchers identified nearly 27,000 genes, over 10,000 of which were unique to *N. japonicum*. Many stress-related genes were differentially expressed during heat exposure, including HSPs, LEAs, ROS scavenging genes, and other species-specific families. These results offer a better understanding of how *N. japonicum* responds to heat stress at the genetic level and may support future studies on stress adaptation in plants.

## Aims
This project is aimed at reproducing and reanalyzing selected parts of the study by [Zhou et al. (2023)](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1271357/full), with the goal of comparing the results with those reported in the original study and gaining hands-on experience in applying bioinformatics methods to real sequencing data.

The main analyses include:
- Genome assembly of *Niphotrichum japonicum*
- Genome annotation of the assembled genomic sequences
- Differential gene expression of *N. japonicum* against various time spans of heat stress using RNA-Seq data

The project also aims to develop a clear understanding of commonly used tools and methods in genomics. As the analysis is guided by the reference study, it is hypothesized that similar patterns of heat-responsive gene expression will be observed.

## Study Data
This project is based on publicly available data from the study by Zhou et al. (2023). The datasets were retrieved from the [National Genomics Data Center](https://ngdc.cncb.ac.cn/bioproject/) (accession: PRJCA017860) repository, as referenced in the original article.

All analyses were performed on the [UPPMAX](https://www.uu.se/en/centre/uppmax) high-performance computing cluster, using a subset of the available data to explore specific parts of the original pipeline.

| Data Type | Tissue     | Condition | Technology |
|-----------|------------|-----------|------------|
| DNA-seq (long reads)   | Whole moss tissue (gametophyte)| Normal (untreated)                         | Nanopore       |
| DNA-seq (short reads)  | Whole moss tissue (gametophyte)| Normal (untreated)                         | Illumina       |
| RNA-seq                | Whole moss tissue (gametophyte)| Control and heat-treated (12h) | Illumina       |

## Software Used
| Software                                                                                |  Data Type         | Analysis                   |
|-----------------------------------------------------------------------------------------|--------------------|----------------------------|
| [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | Illumina           | Read Quality Control      |
| [Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)   | Illumina    | Read Trimming & Cleaning |
| [Flye](https://github.com/mikolmogorov/Flye)                                            | Nanopore (DNA)      | Genome Assembly            |
| [Canu](https://app.readthedocs.org/projects/canu/downloads/pdf/latest/)                 | Nanopore (DNA)      | Genome Assembly            |
| [Pilon](https://github.com/broadinstitute/pilon/wiki)                                   | Illumina (DNA)      | Genome Polishing           |
| [QUAST](https://github.com/ablab/quast)                                                 | Nanopore / Polished | Assembly Quality Assessment|
| [BUSCO](https://busco.ezlab.org/busco_userguide.html)                                   | Nanopore / Polished | Assembly Quality Assessment|
| [BWA](https://bio-bwa.sourceforge.net/bwa.shtml)                                        | Illumina  (DNA)     | Mapping                    |
| [SAMtools](https://www.htslib.org/doc/samtools.html)                                    | Illumina  (DNA)     | Alignment Processing       |
| [RepeatMasker](https://www.animalgenome.org/bioinfo/resources/manuals/RepeatMasker.html)| Nanopore / Polished | Repeat Identification & Soft Masking|
| [HISAT2](https://daehwankimlab.github.io/hisat2/manual/)                                | Illumina (RNA)      | Mapping                    |
| [BRAKER](https://github.com/Gaius-Augustus/BRAKER)                                      | Illumina (RNA) + Protein| Structural Gene Annotation|
| [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper)                              | Predicted Protein Sequences| Functional Gene Annotation|
| [AGAT](https://agat.readthedocs.io/en/latest/index.html)                                | GFF Annotation Files | GFF Processing & Format Conversion |
| [Subread (featureCounts)](https://bioconductor.org/packages/release/bioc/vignettes/Rsubread/inst/doc/SubreadUsersGuide.pdf) | Illumina (RNA) + GFF Annotation File | Read Counting |
| [DESeq2](https://rdrr.io/bioc/DESeq2/man/)                                              | Read Count Matrix    | Differential Expression Analysis |
| [rrvgo](https://bioconductor.org/packages/release/bioc/manuals/rrvgo/man/rrvgo.pdf)     | DEGs + GO Terms      | GO Term Reduction & Visualization |



## Data Management

The entire project—including `data/`, `analyses/`, and `code/`—will be organized and maintained on UPPMAX.  
Each analysis step will have its own subfolder inside the `analyses/` directory, and all scripts will be stored under `code/`.  
The `data/` folder contains symbolic links pointing to the large data files stored on the UPPMAX project storage.    

> **Note:** This directory structure reflects the organization on UPPMAX and may not be fully mirrored in the GitHub repository, as only relevant scripts and documentation are pushed there.


<img width="547" alt="Data_management_screenshot" src="https://github.com/user-attachments/assets/9f4d1f9b-3423-4e8b-9a72-e42dacf0fb98" />

