# Project Plan
This section outlines the overall structure and timeline of the project. It includes a visual workflow diagram summarizing the key analysis steps, as well as a time plan that details when each step is expected to be completed. Together, these components provide a clear overview of how the project will be carried out, ensuring that all core analyses are organized, manageable, and aligned with the course timeline.

## Workflow Diagram

The workflow diagram below outlines the main steps included in the project’s basic analyses (shown in blue and green border boxes), along with the tools that will be used for each step. The core components of the analysis are:

1. Read preprocessing
2. Genome assembly
3. Genome annotation (structural & functional)
4. Differential expression analysis

Additionally, to further explore the data and fulfill the extended requirements for a higher grade, two extra analyses were performed. These are highlighted in orange boxes in the diagram:

1. Alternate genome assembly
2. Gene enrichment analysis of the differentially expressed genes

These steps follow the structure of the reference study and are adapted to fit the scope of this course project.

![Genome Analysis Workflow](https://github.com/user-attachments/assets/90acdd4b-c52f-46fc-9791-f9da79cfe634)

## Timeline

| Completed |  Date  | Task / Process                   | Software              | Estimated Time            |
|-----------|--------|----------------------------------|-----------------------|---------------------------|
| ✓         | 01/04  | GitHub Setup                     | GitHub                | 4h                        |
| ✓         | 03/04  | Project Plan (Lab)               | –                     | 4h                        |
| ✓         | 03/04  | Genome Assembly                  | Flye                  | 7:30h (8 cores)           |
| ✓         | 06/04  | Illumina QC                      | FastQC                | 6 min (2 cores)           |
| ✓         | 06/04  | Illumina Trimming                | Trimmomatic           | 30 min (2 cores)          |
| ✓         | 06/04  | Illumina QC (post-trim)          | FastQC                | 5 min (2 cores)           |
| ✓         | 08/04  | Polishing                        | Pilon                 | 1:45h (4 cores)           |
| ✓         | 08/04  | Assembly Quality Assessment      | QUAST                 | 1 min (2 cores)           |
| ✓         | 08/04  | Assembly Quality Assessment      | BUSCO                 | 10 min (4 cores)          |
| ✓         | 10/04  | Repeat Masking                   | RepeatMasker          | 2h (4 cores)              |
| ✓         | 10/04  | RNA-seq Mapping                  | HISAT2                | 1:30h (4 cores)           |
| ✓         | 14/04  | Structural Annotation            | BRAKER2               | 3:40h (8 cores)           |
| ✓         | 23/04  | Functional Annotation            | EggNOGmapper          | 25 min (4 cores)          |
| ✓         | 26/04  | Read Counting                    | featureCounts         | 2 min (2 cores)           |
| ✓         | 01/05  | Differential Expression Analysis | DESeq2 (R)            | -                         |
| ✓         | 03/05  | GO Enrichment Analysis (extra)   | rrvgo (R)             | -                         |
| ✓         | 09/05  | Genome Assembly (extra)          | Canu                  | 84h (8 cores)             |
| ✓         | 09/05  | Wiki: Grade 4 Questions          | -                     | -                         |
| ✓         | 09/05  | Wiki: Grade 5 Questions          | -                     | -                         |
| ✓         | 11/05  | Wiki: Methods                    | -                     | -                         |
| ✓         | 11/05  | Wiki: Results                    | -                     | -                         |
| ✓         | 13/05  | Wiki: Discussion                 | -                     | -                         |
| ✓         | 20/05  | Slide Preparation                | -                     | -                         |
| ✓         | 23/05  | Submit Project & Finalize Wiki   | -                     | -                         |



