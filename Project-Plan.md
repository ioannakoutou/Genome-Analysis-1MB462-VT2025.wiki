# Project Plan
This section outlines the overall structure and timeline of the project. It includes a visual workflow diagram summarizing the key analysis steps, as well as a time plan that details when each step is expected to be completed. Together, these components provide a clear overview of how the project will be carried out, ensuring that all core analyses are organized, manageable, and aligned with the course timeline.

## Workflow Diagram

The workflow diagram below outlines the main steps included in the project’s basic analyses, along with the tools that will be used for each step. The core components of the analysis are:

1. Read preprocessing
2. Genome assembly
3. Genome annotation (structural & functional)
4. Differential expression analysis

These steps follow the structure of the reference study and are adapted to fit the scope of this course project.

![Genome Analysis Workflow](https://github.com/user-attachments/assets/3c5265f2-ad13-4e5e-a1b6-564ae48201d9)

## Timeline

| Completed |  Date  | Task / Process                   | Data Type       | Software              | Estimated Time            |
|-----------|--------|----------------------------------|-----------------|-----------------------|---------------------------|
| ✓         | 01/04  | GitHub Setup, Project Planning   | –               | GitHub                | 4h                        |
| ✓         | 03/04  | Finalize Project Plan            | –               | –                     | 4h                        |
| ✓         | 03/04  | Genome Assembly                  | Nanopore        | Flye                  | 7:30h (8 cores)           |
| ✓         | 06/04  | Illumina QC                      | Illumina (DNA)  | FastQC                | 15 min                    |
| ✓         | 06/04  | Illumina Trimming                | Illumina (DNA)  | Trimmomatic           | 30 min                    |
| ✓         | 06/04  | Illumina QC (post-trim)          | Illumina (DNA)  | FastQC                | 15 min                    |
|   ⬜️  | 12/04 | Assembly quality assessment          | –                | QUAST & BUSCO          | -                          |
|   ⬜️  | 14/04 | Polishing                            | –                | Pilon                  | ~12h (2 cores)             |
|   ⬜️  | 15/04 | Repeat masking                       | –                | RepeatMasker           | ~1h 40min (4 cores)        |
|   ⬜️  | 16/04 | RNA-seq mapping                      | Illumina (RNA)   | HISAT2                 | ~20 min (16 cores)         |
|   ⬜️  | 22/04 | Structural annotation                | –                | BRAKER2                | ~3h (8–16 cores)           |
|   ⬜️  | 23/04 | Functional annotation                | –                | EggNOGmapper           | ~2h (1 core)               |
|   ⬜️  | 25/04 | Read counting                        | –                | featureCounts          | ~12h for 6 samples (1 core)|
|   ⬜️  | 01/05 | DESeq2 analysis                      | –                | DESeq2 (R)             | -                          |
|   ⬜️  | 04/05 | Create results figures               | –                | R, plotting tools      | -                          |
|   ⬜️  | 10/05 | Start wiki write-up (Results)        | –                | –                      | -                          |
|   ⬜️  | 23/05 | Finalize wiki                        | –                | –                      | -                          |
|   ⬜️  |25–27/05| Prepare slides                      | –                | –                      | -                          |
|   ⬜️  | 28/05 | Final presentation                   | –                | –                      | -                          |


