# Results

The Results section presents the main findings from each stage of the analysis, including numerical outputs, summary tables, and graphical visualizations. It covers core steps such as read preprocessing, genome assembly and evaluation, annotation, and differential expression analysis, alongside additional analyses performed for deeper insight. Key results are supported by figures and interpreted concisely to highlight the biological relevance of the experiment.

## Read Preprocessing

## [00_FastQC](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#00_fastqc)

The initial quality assessment of the raw Illumina paired-end reads was performed using FastQC (v0.11.9). FastQC generates an `HTML` report for each input file, summarizing key quality metrics such as per-base sequence quality, GC content, sequence duplication levels, and detection of adapter contamination.

The forward Illumina read (R1) underwent quality assessment, and the main results are illustrated in Figure 1a and Figure 1b. Overall, the read displayed high quality across most metrics. The per-base sequence quality remained consistently high throughout the read length, with median Phred scores well above Q30, except for a slight drop and variability at the 3′ end, which is an expected pattern in Illumina data. Three modules received a warning flag: Per base sequence content, Sequence length distribution, and Sequence duplication levels. However, the forward read was overall deemed to be of sufficient quality for downstream analyses. The complete FASTQC report (R1) is available for download [here](https://github.com/user-attachments/files/19692148/chr3_illumina_R1.fastq.gz.FastQC.Report.pdf).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/8a86b6a8-30b7-4d80-ae07-58cb400c7add" alt="Figure 1a" width="43%"/><br>
      <i>Figure 1a: FastQC summary for forward read (R1).</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/b8a647bf-be2c-46d5-8e55-6d19b8e39890" alt="Figure 1b" width="100%"/><br>
      <i>Figure 1b: Per-base sequence quality plot for forward read (R1).</i>
    </td>
  </tr>
</table>

A similar pattern of results was observed for the reverse Illumina read (R2), as shown in Figure 2a and Figure 2b, confirming that both forward and reverse reads were of high quality prior to trimming. This suggests that the dataset was already relatively clean, however, quality trimming with Trimmomatic was still applied to ensure optimal read quality for downstream analyses. The complete FASTQC report (R2) is available for download [here](https://github.com/user-attachments/files/19692150/chr3_illumina_R2.fastq.gz.FastQC.Report.pdf).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/96692d7e-db29-407c-839e-8d33f719bb0a" alt="Figure 2a" width="43%"/><br>
      <i>Figure 2a: FastQC summary for reverse read (R2).</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/9ac6cb25-6208-499e-9d9b-8d76ee7909c9" alt="Figure 2b" width="100%"/><br>
      <i>Figure 2b: Per-base sequence quality plot for reverse read (R2).</i>
    </td>
  </tr>
</table>

## [01_Trimmomatic](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#01_Trimmomatic)

Trimming of the Illumina paired-end reads was performed using Trimmomatic (v0.39) to remove low-quality bases and any remaining adapter sequences. Although initial FastQC reports indicated that the dataset was already of high quality, trimming was conducted to further optimize the reads for downstream alignment and polishing steps. 

Trimmomatic was run in paired-end mode, and the summary log reported that:

- 96.13% of read pairs survived as proper pairs
- 2.06% were retained as forward-only reads
- 1.41% as reverse-only reads
- Only 0.40% of read pairs were dropped entirely

These results indicate that minimal trimming was required, which is consistent with the high quality observed in the initial FastQC analysis. The small proportion of unpaired or discarded reads confirms that the dataset was already clean, and trimming mostly helped to remove a few low-quality bases and ensure adapter sequences were fully gone.

## [02_FastQC_Post-Trimming](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#02_FastQC_Post-Trimming)

FastQC was executed again on the paired Illumina reads after trimming to evaluate the effectiveness of the preprocessing step. Unpaired reads generated during trimming were not included in this quality assessment. As shown in Figure 3a and Figure 3b for the forward read (R1), and Figure 4a and Figure 4b for the reverse read (R2), the quality metrics remained mostly consistent with the pre-trimming evaluation, with only minor improvements observed.

Overall, the quality profiles remained nearly identical to the pre-trimming results, indicating that Trimmomatic had minimal impact on the dataset. This outcome was expected, as the initial FastQC reports had already shown high-quality reads. The same warning modules were flagged as before, with the exception of Sequence Duplication Levels, which improved and passed in the reverse read (R2), suggesting a minor benefit from the trimming step. The complete FASTQC reports are available for download [here](https://github.com/user-attachments/files/19692354/chr3_illumina_R1_trimmed_paired.fastq.gz.FastQC.Report.pdf) (R1) and [here](https://github.com/user-attachments/files/19692411/chr3_illumina_R2_trimmed_paired.fastq.gz.FastQC.Report.pdf) (R2).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/e657287b-3872-40a6-ae83-2cda93a468e8" alt="Figure 3a" width="45%"/><br>
      <i>Figure 3a: FastQC summary for trimmed forward read (R1).</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/1a722c9d-0316-4834-b381-8f25d8cc3f81" alt="Figure 3b" width="100%"/><br>
      <i>Figure 3b: Per-base sequence quality plot for trimmed forward read (R1).</i>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/aea792d4-513c-4dae-8c74-e70bd6009376" alt="Figure 4a" width="45%"/><br>
      <i>Figure 4a: FastQC summary for trimmed reverse read (R2).</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/26715e83-478c-44be-8c96-d7f42680fe2b" alt="Figure 4b" width="100%"/><br>
      <i>Figure 4b: Per-base sequence quality plot for trimmed reverse read (R2).</i>
    </td>
  </tr>
</table>

## Genome Assembly

## [03_Flye](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#03_Flye)

The main outputs from Flye (v2.9.5), which was run on Nanopore data, are:

- `assembly.fasta`: final set of polished contigs  
- `assembly_info.txt`: contains contig statistics such as length, coverage, circularity, etc.  
- `assembly_graph.{gfa|gv}`: the final repeat graph in GFA and Graphviz format  

A total of 47 contigs were produced, with a combined assembly length of approximately 16.9 Mb. The longest contig was about 4.6 Mb with 603× coverage, and coverage across contigs ranged from around 20× to over 800×.  

The assembly graph was also visualized using [Bandage](https://github.com/rrwick/Bandage) v0.8.1 (Figure 4). 
While the structure was mostly linear, a few internal loops and branches were present, likely corresponding to repetitive regions. Although these could not be fully resolved, Flye still managed to generate a reliable set of linear contigs that were used as the final assembly.

<div align="center">
  <img src="https://github.com/user-attachments/assets/76e6f0ed-685c-404f-8a6a-d8192ae3e32d" width="550">
</div>

<p><em>Figure 4: Final repeat graph generated by Flye and visualized with Bandage. Nodes represent contigs, and edges show connections through repetitive regions. The main path corresponds to the assembled chromosome, while internal loops and branches reflect unresolved repeats or ambiguities in the assembly graph.</em></p>

## [04_Pilon](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#04_Pilon)

Following genome assembly with Flye, the draft genome was polished using Pilon v1.24 to enhance base-level accuracy by correcting potential errors introduced by ONT sequencing. The polishing process produced a new genome file (`polished_assembly.fasta`), which served as the final assembly for downstream evaluation and analysis. According to the log, the mean fragment coverage during polishing was 289×, indicating strong support from the Illumina reads and increasing the confidence in base correction. Although no correction summary file was generated in this run, the quality of the polished genome will be evaluated in the following steps using QUAST and BUSCO.

## [05_QUAST](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#05_QUAST)

QUAST(v5.0.2) was used to assess the quality of the polished chromosome 3 assembly by reporting key statistics related to contiguity and base composition. The final assembly comprises 47 contigs, totaling approximately 16.95 Mb in length, with the largest contig reaching 4.66 Mb. The N50 value is 2.07 Mb, meaning that half of the assembled sequence is contained in contigs of this length or longer, while the L50 is 3, indicating that just three contigs account for 50% of the total assembly length. The GC content was 41.92%, a value consistent with plant genomes, further supporting the overall quality and reliability of the assembly. No gaps were identified. A summary of the key statistics is presented in the Table 1 below, and the complete QUAST report is available for download [here](https://github.com/user-attachments/files/19653533/report.pdf).

<div align="center">

_Table 1. Summary of QUAST assembly metrics._

| Metric                    | Value      |
|---------------------------|------------|
| Assembly size (chr3) (bp) | 16,954,403 |
| Largest contig (bp)       | 4,655,291  |
| N50 of contig (bp)        | 2,073,005  |
| L50                       | 3          |
| GC content (%)            | 41.92      |

</div>

## [06_BUSCO](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#06_BUSCO)

After QUAST, BUSCO (v5.7.1) was used to evaluate the completeness of the polished chromosome 3 assembly by identifying conserved single-copy orthologs from the embryophyta_odb10 lineage dataset (created on 2024-01-08). The analysis was performed in genome mode using `miniprot` (default) as the gene predictor. Out of 1614 searched BUSCO groups, 152 (9.4%) were identified as complete, with 146 being single-copy and 6 duplicated. A small number (7) were fragmented, while the majority (1455) were missing.

Although a high BUSCO score is typically around 95% for whole-genome assemblies, our result of 9.4% is not unexpected given that the analysis was conducted on a single chromosome (chr3) rather than the entire genome. Since BUSCO evaluates completeness based on the presence of conserved orthologs typically distributed across the genome, a low score is expected when only a fraction of the genome is analyzed. This score simply reflects the limited gene content expected on a single chromosome, rather than a quality issue with the assembly itself.

A summary of the BUSCO results is presented in Table 2 and visualized in the barplot in Figure 5.

<table>
  <tr>
    <td align="center" width="30%">
      <p><i>Table 2. Summary of BUSCO Assessment Results.</i></p>
      <table>
        <thead>
          <tr><th>Metric</th><th>Value</th></tr>
        </thead>
        <tbody>
          <tr><td>Total BUSCO groups</td><td>1614</td></tr>
          <tr><td><b>Complete BUSCOs (C)</b></td><td><b>152 (9.4%)</b></td></tr>
          <tr><td>&emsp;└── Single-copy (S)</td><td>146 (9.0%)</td></tr>
          <tr><td>&emsp;└── Duplicated (D)</td><td>6 (0.4%)</td></tr>
          <tr><td>Fragmented (F)</td><td>7 (0.4%)</td></tr>
          <tr><td>Missing (M)</td><td>1455 (90.2%)</td></tr>
        </tbody>
      </table>
    </td>
    <td align="center" width="60%">
      <img src="https://github.com/user-attachments/assets/4b8dcd9d-143d-421c-bc49-57381f2d3040" alt="BUSCO Assessment" width="80%"/><br>
      <i>Figure 5: BUSCO assessment of the polished chr3 assembly based on the embryophyta_odb10 dataset.</i>
    </td>
  </tr>
</table>

## Genome Annotation

## [07_RepeatMasker](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#07_RepeatMasker)
Following genome assembly and polishing, the next key step in genome annotation is to identify and mask repetitive elements, as these can disrupt accurate gene prediction and downstream analyses. Repeat masking helps prevent such issues by marking repetitive regions before annotation.

RepeatMasker (v4.1.5) was used to soft-mask repetitive elements in the polished chromosome 3 assembly. Out of a total genome length of approximately 17 Mbp, 21.17% was identified and masked as repetitive DNA, with the most abundant repeat class being LTR elements, followed by LINEs and DNA transposons. Unclassified elements made up over 12% of the genome, while smaller proportions were assigned to simple repeats and low-complexity regions (Table 3).

<div align="center">

_Table 3. Summary of repetitive elements identified and masked by RepeatMasker in the N. japonicum chr3 assembly._

| **Repeat Category**                          | **Number of Elements** | **Bases Masked** | **% of Genome** |
|----------------------------------------------|------------------------|------------------|------------------|
| **Retroelements**                            | 640                    | 1,067,876        | 6.30%            |
| └── LINEs (L1/CIN4)                          | 262                    | 241,327          | 1.42%            |
| └── LTR elements                             | 378                    | 826,549          | 4.88%            |
| &nbsp;&nbsp;&nbsp;&nbsp;└── Ty1/Copia        | 12                     | 16,435           | 0.10%            |
| &nbsp;&nbsp;&nbsp;&nbsp;└── Gypsy/DIRS1      | 366                    | 810,114          | 4.78%            |
| **DNA transposons**                          | 437                    | 295,155          | 1.74%            |
| └── hobo-Activator                           | 31                     | 14,659           | 0.09%            |
| └── Tc1-IS630-Pogo                           | 91                     | 52,364           | 0.31%            |
| **Unclassified**                             | 6,078                  | 2,073,337        | 12.23%           |
| **Simple repeats**                           | 2,570                  | 120,435          | 0.71%            |
| **Low complexity regions**                   | 600                    | 33,083           | 0.20%            |
| **Total masked**                             | —                      | 3,589,886        | **21.17%**       |

</div>

## [08_HISAT2](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#08_HISAT2)
The RNA-seq alignment using HISAT2 (v2.2.1) completed successfully for all six paired-end samples. Each sample was aligned to the soft-masked assembly of chromosome 3, and the resulting BAM files were sorted and indexed. Alignment rates across the six RNA-seq samples ranged from 9.22% to 10.47% (Table 4). Although relatively low, this is expected given that alignment was performed against a single chromosome (chr3) rather than the complete genome. The alignments were still sufficient for downstream applications such as gene prediction and expression quantification.

<div align="center">

_Table 4. Summary of HISAT2 alignment rates across RNA-seq samples._

| Sample               | Mapped Reads (%) |
|----------------------|------------------|
| Control_1            | 10.47%           |
| Control_2            | 9.22%            |
| Control_3            | 9.45%            |
| Heat_treated_42_12h_1| 9.88%            |
| Heat_treated_42_12h_2| 9.64%            |
| Heat_treated_42_12h_3| 10.24%           |

</div>

## [09_BRAKER2](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#09_BRAKER2)

Structural genome annotation of chr3 was carried out using BRAKER2 (v2.1.6), which combined RNA-seq alignments and protein sequence data to predict gene models. This approach improved the accuracy of gene prediction by incorporating both transcriptomic and protein-based evidence. A summary of the predicted genomic features is shown in Table 5. These values were obtained by counting feature types in the raw GFF3 file produced by the tool.

<div align="center">

_Table 5. Summary of BRAKER2 results._

| Feature       | Count     |
|---------------|-----------|
| gene          | 3,018     |
| mRNA          | 3,335     |
| exon          | 18,396    |
| intron        | 15,061    |
| CDS           | 18,396    |
| start_codon   | 3,332     |
| stop_codon    | 3,329     |

</div>

On average, each predicted gene contained approximately 6 exons, which is consistent with typical gene structures observed in plant genomes, while the number of predicted mRNAs slightly exceeds the number of genes, suggesting limited alternative splicing in this dataset. 

## [10_eggNOG-mapper](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#10_eggNOG-mapper)

Following structural annotation, functional annotation was performed using eggNOG-mapper (v2.1.9), which assigned Gene Ontology (GO) terms, COG functional categories, and protein descriptions to the predicted gene models. Out of 3,018 predicted mRNAs, 1,554 (51.5%) had a matching entry in the database, while 1,464 (48.5%) had no match and were considered hypothetical proteins. This likely reflects limited database coverage or the fact that the annotation was performed on a single chromosome (chr3). Figure 6 shows the distribution of COG functional categories among annotated genes. The most abundant category was S: Function unknown, followed by O: Post-translational modification, K: Transcription and T: Signal transduction mechanisms.

<div align="center">
  <img src="https://github.com/user-attachments/assets/126c4325-72df-4fd6-b34b-8c31a04bb5b1" width="900">
</div>

<p><em>Figure 6: COG category distribution of annotated genes based on eggNOG-mapper results. Bars represent the number of genes assigned to each functional category.</em></p>

## Differential Expression Analysis
 
## [11_featureCounts](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#11_featureCounts)

After the genome annotation was completed, featureCounts (from the Subread package, v2.0.3) was used as the first step for the differential expression analysis. It generated a count matrix by assigning read pairs from six RNA-seq samples (three control and three heat-treated) to annotated genes. The resulting count matrix contained one row for each annotated gene. The first six columns of the matrix provided information about the gene, including the gene identifier (`Geneid`), the contig name (`Chr`), the start and end positions (`Start`, `End`), the strand orientation (`Strand`), and the feature length (`Length`). The following columns reported the number of assigned read pairs for each of the six RNA-seq samples. In addition to the count matrix, featureCounts generated a summary report providing statistics on the assignment of reads to genes. A summary of these results is presented in Table 6. Across all six RNA-seq samples, between approximately 1.6 and 1.8 million read pairs were successfully assigned to annotated genes. The majority of unassigned reads were due to unmapped alignments, reflecting the expected limitations of mapping RNA-seq data to a single chromosome assembly (chr3).
<div align="center">

_Table 6. Summary of read assignment statistics across the six RNA-seq samples._

| Status                       | Control_1 | Control_2 | Control_3 | Heat_treated_42_12h_1 | Heat_treated_42_12h_2 | Heat_treated_42_12h_3 |
|------------------------------|-----------|-----------|-----------|-----------------------|-----------------------|-----------------------|
| Assigned                     | 1,862,071 | 1,671,537 | 1,747,812 | 1,736,251             | 1,682,514             | 1,881,983             |
| Unassigned_Unmapped          | 19,512,516| 20,003,266| 20,858,777| 20,197,621            | 19,662,023            | 20,027,888            |
| Unassigned_Read_Type         | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_Singleton         | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_MappingQuality    | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_Chimera           | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_FragmentLength    | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_Duplicate         | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_MultiMapping      | 429,629   | 318,477   | 387,142   | 436,030               | 373,289               | 359,047               |
| Unassigned_Secondary         | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_NonSplit          | 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_NoFeatures        | 122,932   | 153,485   | 133,857   | 118,148               | 113,432               | 148,782               |
| Unassigned_Overlapping_Length| 0         | 0         | 0         | 0                     | 0                     | 0                     |
| Unassigned_Ambiguity         | 31,116    | 32,156    | 32,884    | 32,725                | 30,245                | 31,463                |

</div>

## [12_DESeq2](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#12_DESeq2)

Differential expression analysis was performed using DESeq2 (v1.44.0) to compare gene expression between heat-treated and control samples. The goal was to identify genes whose expression levels were significantly altered in response to heat stress.

To assess sample quality and global expression patterns, a principal component analysis (PCA) was performed on the rlog-transformed count data (Figure 7). The plot showed clear clustering of samples by treatment condition, with the first principal component (PC1) capturing the majority of the variance. One control replicate (Control_1) was slightly separated along PC2, likely reflecting minor technical variation. Overall, the samples clustered consistently within groups, confirming a strong treatment effect.

<div align="center">
  <img src="https://github.com/user-attachments/assets/79f67d73-d182-4353-aef3-c914282cd4d5" width="800">
</div>

<p><em>Figure 7: Principal component analysis (PCA) plot of rlog-transformed gene expression data. Each point represents a sample, colored by treatment group, with PC1 and PC2 shown on the axes.</em></p>

Genes were considered significantly differentially expressed if they met the thresholds `padj < 0.05` and `|log₂FC| > 2`. Based on this criteria, a total of 287 genes were identified as differentially expressed, including 139 upregulated and 148 downregulated genes in the heat-treated samples compared to controls. Figures 8–11 provide an overview of the differential expression results.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/8618ef54-52fe-4c8f-99ff-6156cb0c82a1" alt="Figure 8" width="100%"/><br>
      <i>Figure 8: Number of downregulated and upregulated genes.</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/8e3ac60a-de7d-45c7-856d-7f059bedb0fa" alt="Figure 9" width="100%"/><br>
      <i>Figure 9: MA plot of differential expression.</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/0eb5438c-a1ea-4c25-ac2c-3ea76b969e3f" alt="Figure 10" width="100%"/><br>
      <i>Figure 10: Volcano plot of differential expression.</i>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/3a4c2f05-78d5-41f3-8a30-890659688daf" alt="Figure 11" width="100%"/><br>
      <i>Figure 11: Heatmap of differentially expressed genes.</i>
    </td>
  </tr>
</table>

The number of differentially expressed genes is summarized in the barplot (Figure 8), showing a nearly equal split between upregulated and downregulated genes. This distribution is further supported by the MA plot (Figure 9), which displays the log2FoldChange against mean expression levels and highlights DEGs across the full dynamic range. The volcano plot (Figure 10) combines fold change and statistical significance, clearly separating significantly regulated genes from non-significant ones. Finally, the heatmap (Figure 11) presents normalized expression profiles for all DEGs, showing clear clustering by treatment group. While replicate consistency was high overall, Control_1 displayed a slightly distinct expression pattern in some genes, consistent with its PC2 shift in the PCA plot.

As a final step, the functional composition of the differentially expressed genes was explored by analyzing COG functional categories based on eggNOG-mapper annotations. As shown in Figure 12, the most represented category was S: Function unknown, followed by G: Carbohydrate transport and metabolism, O: Post-translational modification, K: Transcription, and T: Signal transduction mechanisms. These categories are frequently involved in cellular stress responses and regulation, suggesting active transcriptional and molecular adjustments in response to heat treatment.

<div align="center">
  <img src="https://github.com/user-attachments/assets/a3afe766-32d0-48bb-94b2-5595ace4a934" width="800">
</div>

<p><em>Figure 12: COG category distribution of differentially expressed genes. Bars represent the number of DEGs assigned to each functional category.</em></p>

## Extra Analyses

## [13_rrvgo](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#13_rrvgo)

To  improve the interpretability of the enriched Gene Ontology (GO) terms associated with differentially expressed genes (DEGs), the R package rrvgo (v1.16.0) was used. The analysis focused on GO terms classified under the Biological Process (BP) ontology and relied on enrichment results to highlight biologically meaningful categories.  GO terms were clustered based on semantic similarity and summarized using a threshold of 0.7 to identify representative parent terms. As illustrated in Figure 13, the most prominent functional themes include:

1. **Response to heat**, directly aligned with the experimental condition, validating the analysis by highlighting temperature stimulus–responsive genes 
2. **Cellular response to acid chemical**, reflecting activation of cellular defense mechanisms against chemically induced stress, which may overlap with oxidative or pH-related responses triggered by heat stress
3. Morphogenesis of a branching structure and Inorganic ion homeostasis. While not directly linked to heat stress, they may indicate underlying developmental or physiological adjustments in response to the treatment.

<div align="center">
  <img src="https://github.com/user-attachments/assets/0081f545-86e8-4ea0-b752-bd513a703d54" width="800">
</div>

<p><em>Figure 13: Treemap of reduced GO terms. Each box represents a representative GO term summarizing a group of similar biological processes. Box size reflects the statistical significance of the term.</em></p>

## [14_Canu](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#14_Canu)

As an extra analysis, chromosome 3 was assembled using the Canu assembler (v2.2) to explore an alternative long-read assembly strategy. To assess the quality of the resulting assembly, QUAST and BUSCO were used to report key metrics.

QUAST (v5.0.2) was used to assess the quality of the chromosome 3 assembly generated by Canu by reporting key statistics related to contiguity and base composition. The final assembly comprises 111 contigs, totaling approximately 21.85 Mb in length, with the largest contig reaching 5.68 Mb. The N50 value is 1.72 Mb, meaning that half of the assembled sequence is contained in contigs of this length or longer, while the L50 is 4. The GC content was 41.96%, consistent with plant genomes and supporting the integrity of the assembly. No gaps were detected. A summary of the key statistics is presented in Table 7 below, and the complete QUAST report is available for download [here](https://github.com/user-attachments/files/20143877/report.pdf).

<div align="center">

_Table 7. Summary of QUAST assembly metrics._

| Metric                    | Value      |
|---------------------------|------------|
| Assembly size (chr3) (bp) | 21,851,510 |
| Largest contig (bp)       | 5,679,380  |
| N50 of contig (bp)        | 1,718,990  |
| L50                       | 4          |
| GC content (%)            | 41.96      |

</div>

After QUAST, BUSCO (v5.7.1) was used to evaluate the completeness of the chromosome 3 assembly produced by Canu. The analysis was run in genome mode using miniprot as the default gene predictor. Out of 1,614 BUSCO groups searched, 150 (9.3%) were identified as complete, including 113 single-copy and 37 duplicated. A small number (7) were classified as fragmented, while the majority (1,457) were missing.

A summary of the BUSCO results is presented in Table 8 and visualized in the barplot in Figure 14.

<table>
  <tr>
    <td align="center" width="30%">
      <p><i>Table 8. Summary of BUSCO Assessment Results.</i></p>
      <table>
        <thead>
          <tr><th>Metric</th><th>Value</th></tr>
        </thead>
        <tbody>
          <tr><td>Total BUSCO groups</td><td>1614</td></tr>
          <tr><td><b>Complete BUSCOs (C)</b></td><td><b>150 (9.3%)</b></td></tr>
          <tr><td>&emsp;└── Single-copy (S)</td><td>113 (7.0%)</td></tr>
          <tr><td>&emsp;└── Duplicated (D)</td><td>37 (2.3%)</td></tr>
          <tr><td>Fragmented (F)</td><td>7 (0.4%)</td></tr>
          <tr><td>Missing (M)</td><td>1457 (90.3%)</td></tr>
        </tbody>
      </table>
    </td>
    <td align="center" width="60%">
      <img src="https://github.com/user-attachments/assets/23dec0c3-edb2-4201-aa64-be57f5507baa" alt="BUSCO Assessment" width="80%"/><br>
      <i>Figure 14: BUSCO assessment of the chr3 assembly based on the embryophyta_odb10 dataset.</i>
    </td>
  </tr>
</table>

Overall, the Flye assembly showed slightly better continuity and gene completeness compared to Canu. This is expected, as the Flye output was polished with Illumina short reads, whereas the Canu assembly remained unpolished. While Canu produced a larger assembly with a longer largest contig, Flye yielded fewer contigs, a higher N50, and more complete single-copy BUSCOs. 