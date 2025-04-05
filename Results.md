# Results
> *To be completed after the analysis is performed.*

## Read Preprocessing
<!-- 
SMALL DESCRIPTION 
-->

## [00_FastQC](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#00_fastqc)
The initial quality assessment of the raw Illumina paired-end reads was performed using FastQC v0.11.9. FastQC generates an `HTML` report for each input file, summarizing key quality metrics such as per-base sequence quality, GC content, sequence duplication levels, and detection of adapter contamination.

The forward Illumina read (R1) underwent quality assessment, and the main results are illustrated in Figure 1a and Figure 1b. Overall, the read displayed high quality across most metrics. The per-base sequence quality remained consistently high throughout the read length, with median Phred scores well above Q30, except for a slight drop and variability at the 3′ end, which is an expected pattern in Illumina data. Three modules received a warning flag: Per base sequence content, Sequence length distribution, and Sequence duplication levels. However, the forward read was overall deemed to be of sufficient quality for downstream analyses.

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

A similar pattern of results was observed for the reverse Illumina read (R2), as shown in Figure 2a and Figure 2b, confirming that both forward and reverse reads were of high quality prior to trimming. This suggests that the dataset was already relatively clean, however, quality trimming with Trimmomatic was still applied to ensure optimal read quality for downstream analyses.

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
Trimming of the Illumina paired-end reads was performed using Trimmomatic v0.39 to remove low-quality bases and any remaining adapter sequences. Although initial FastQC reports indicated that the dataset was already of high quality, trimming was conducted to further optimize the reads for downstream alignment and polishing steps. 

Trimmomatic was run in paired-end mode, and the summary log reported that:

- 96.13% of read pairs survived as proper pairs
- 2.06% were retained as forward-only reads
- 1.41% as reverse-only reads
- Only 0.40% of read pairs were dropped entirely

These results indicate that minimal trimming was required, which is consistent with the high quality observed in the initial FastQC analysis. The small proportion of unpaired or discarded reads confirms that the dataset was already clean, and trimming mostly helped to remove a few low-quality bases and ensure adapter sequences were fully gone.

## [02_FastQC_Post-Trimming](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#02_FastQC_Post-Trimming)
FastQC was executed again on the paired Illumina reads after trimming to evaluate the effectiveness of the preprocessing step. Unpaired reads generated during trimming were not included in this quality assessment. As shown in Figure 3a and Figure 3b for the forward read (R1), and Figure 4a and Figure 4b for the reverse read (R2), the quality metrics remained mostly consistent with the pre-trimming evaluation, with only minor improvements observed.

Overall, the quality profiles remained nearly identical to the pre-trimming results, indicating that Trimmomatic had minimal impact on the dataset. This outcome was expected, as the initial FastQC reports had already shown high-quality reads. The same warning modules were flagged as before, with the exception of Sequence Duplication Levels, which improved and passed in the reverse read (R2), suggesting a minor benefit from the trimming step.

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
> *To be completed.*
<!-- 
SMALL DESCRIPTION 
-->

## [03_Flye](https://github.com/ioannakoutou/Genome-Analysis-1MB462-VT2025/wiki/Methods#03_Flye)
The main outputs from Flye v2.9.5, which was run on Nanopore data, are:

- `assembly.fasta`: final set of polished contigs  
- `assembly_info.txt`: contains contig statistics such as length, coverage, circularity, etc.  
- `assembly_graph.{gfa|gv}`: the final repeat graph in GFA and Graphviz format  
- `params.json`: record of run parameters  
- `flye.log`: full execution log  

A total of 47 contigs were produced, with a combined assembly length of approximately 16.9 Mb. The longest contig was about 4.6 Mb with 603× coverage, and coverage across contigs ranged from around 20× to over 800×.  

The assembly graph was also visualized using [Bandage](https://github.com/rrwick/Bandage) v0.8.1 (Figure 4). 
While the structure was mostly linear, a few internal loops and branches were present, likely corresponding to repetitive regions. Although these could not be fully resolved, Flye still managed to generate a reliable set of linear contigs that were used as the final assembly.

<div align="center">
  <img src="https://github.com/user-attachments/assets/76e6f0ed-685c-404f-8a6a-d8192ae3e32d" width="550">
</div>

<p><em>Figure 4: Final repeat graph generated by Flye and visualized with Bandage. Nodes represent contigs, and edges show connections through repetitive regions. The main path corresponds to the assembled chromosome, while internal loops and branches reflect unresolved repeats or ambiguities in the assembly graph.</em></p>





