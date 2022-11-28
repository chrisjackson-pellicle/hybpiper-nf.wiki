**Documentation update in progress 28 November 2022**

Your top-level results folder will be called `results`, unless you provided an alternative name via the `--outdir <directory_name>` option. It will contain a number of subfolders, which are described below.

- **`00_translated_target_file`**

  This folder will only be present if you've run the pipeline with the `--translate_target_file_for_blastx` flag. It contains the files:
  - `target_file_translated.fasta`. A fasta file with protein translations of your nucleotide target file sequences. **Note:** it is expected that your nucleotide target file sequences can be translated correctly in the first forwards frame. 
  - `translation_warnings.txt`. A text file containing warnings for nucleotide target file sequences that either a) were not a multiple of three and hence did not comprise complete codons only; or b) contained stop codons in the translated protein. 


- **`01_namelist`**

  This folder contains the text file `namelist.txt`, containing a list of sample names. These names are derived from the common prefix preceding the first underscore (`_`) in your read files. For example, if your read files are named:

      79678_LibID81729_HF7CKAFX2_TGAATGCC-TGTCTAGT_L001_R1.fastq
      79678_LibID81729_HF7CKAFX2_TGAATGCC-TGTCTAGT_L001_R2.fastq
      79678_LibID81729_HF7CKAFX2_TGAATGCC-TGTCTAGT_L002_R1.fastq
      79678_LibID81729_HF7CKAFX2_TGAATGCC-TGTCTAGT_L002_R2.fastq
      79679_LibID81730_HF7CKAFX2_GCAACTAT-TCGTTGAA_L001_R1.fastq
      79679_LibID81730_HF7CKAFX2_GCAACTAT-TCGTTGAA_L001_R2.fastq
      79679_LibID81730_HF7CKAFX2_GCAACTAT-TCGTTGAA_L002_R1.fastq
      79679_LibID81730_HF7CKAFX2_GCAACTAT-TCGTTGAA_L002_R2.fastq

   ...then `namelist.txt` will contain:

      79678
      79679


- **`02_reads_combined_lanes`**

  This folder will only be present if you've run the pipeline with the `--combine_read_files` flag. It contains read files that have been grouped and concatenated via a common file name prefix, defaulting to the text preceding the first underscore (`_`) in file names. This is useful if your samples have been run across multiple lanes, and you need to combine all forward and reverse files (separately, of course) for each sample prior to analysis. For example, given the reads set above, this folder will contain the files:

      79678_combinedLanes_R1.fastq
      79678_combinedLanes_R2.fastq
      79679_combinedLanes_R1.fastq
      79679_combinedLanes_R2.fastq

See [here][9] for more details. 

- **`03a_trimmomatic_logs`**

  This folder will only be present if the pipeline was run with the `--use_trimmomatic` flag. It contains a Trimmomatic `*.log` file for each sample. These log files record the Trimmomatic primers and run parameters, as well as the number of reads passing QC. For example:

      TrimmomaticPE: Started with arguments:
      -phred33 -threads 10 79678_combinedLanes_R1.fastq 79678_combinedLanes_R2.fastq 79678_combinedLanes_R1_forward_paired.fq 79678_combinedLanes_R1_forward_unpaired.fq 79678_combinedLanes_R2_reverse_paired.fq 79678_combinedLanes_R2_reverse_unpaired.fq ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10:1:true LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36
      Using PrefixPair: 'TACACTCTTTCCCTACACGACGCTCTTCCGATCT' and 'GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCT>PE1TACACTCTTTCCCTACACGACGCTCTTCCGATCT'
      Using Long Clipping Sequence: 'AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTA>PE2GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCT'
      Using Long Clipping Sequence: 'AGATCGGAAGAGCACACGTCTGAACTCCAGTCA'
      ILLUMINACLIP: Using 1 prefix pairs, 2 forward/reverse sequences, 0 forward only sequences, 0 reverse only sequences
      Input Read Pairs: 336367 Both Surviving: 297073 (88.32%) Forward Only Surviving: 24179 (7.19%) Reverse Only Surviving: 6362 (1.89%) Dropped: 8753 (2.60%)
      TrimmomaticPE: Completed successfully


- **`03b_trimmomatic_paired_and_single_reads`**

  This folder will only be present if the pipeline was run with the `--use_trimmomatic` flag. If a directory of paired-end read files was used a pipeline input, this folder will contain a forwards and reverse file for paired reads passing the Trimmomatic QC, and a file of orphaned reads (i.e. those reads with a mate that didn't pass QC. For example:

      79678_combinedLanes_R1_forward_paired.fq
      79678_combinedLanes_R2_reverse_paired.fq
      79678_combinedLanes_both_unpaired.fq


- **`03c_trimmomatic_single_reads`**

  This folder will only be present if the pipeline was run with the `--use_trimmomatic` flag. If a directory of single-end read files was used a pipeline input, this folder will contain a file of reads passing the Trimmomatic QC. For example:

      79678_trimmed_single.fastq


- **`04_processed_gene_directories`**

   This folder contains a subfolder for each of your samples, corresponding to the output of running the original HybPiper scripts. The contents of these folders are largely described on the original HybPiper Wiki [here][3]. Additional files produced by HybPiper-RBGV in each main sample subfolder are:

   - `<sample_name>_genes_with_supercontigs.csv`. A comma-separated-values file collated from per-gene supercontig reports (see below). Contains per-gene information on whether a supercontig was created (i.e. if no single long contig existed) or not. If a supercontig approach was used to generate a locus sequence, the SPAdes contigs used are listed, along with the contig extraction coordinates required to trim overlapping contig termini when creating the supercontig. This latter process is new in HybPiper-RGBV, and is necessary to avoid adding repeats into loci sequences which can otherwise occur in some cases (in worst-case scenarios, a HybPiper locus sequence could previously consist of two very similar contigs concatenated head to tail, resulting in a large tandem repeat). For example, the `.csv` file might contain:


       |Sample name|Gene name |SPAdes contigs and extraction coordinates|
       |---|---|---|
       |79678|5426|NODE_1_length_1984_cov_17.131620 [374 1599]|NODE_2_length_639_cov_5.523132 [372 None]
       |79678|4796|NODE_4_length_450_cov_5.361930 [98 176]|NODE_1_length_3133_cov_10.865510 [532 None]
       |79678|6601|No supercontig created

       ...etc
  

   - `<sample_name>_supercontigs_with_discordant_reads.csv`. A comma-separated-values file collated from per-gene supercontig discordant_reads reports (see below). As described [here][1], the HybPiper supercontig approach can sometimes concatenate contigs from different paralogs to create a locus sequence. HybPiper-RBGV has a (currently very rough) [approach][6] to detect such cases. This `.csv` file lists any such target locus that is potentially chimeric sequence, e.g.:

        |Sample name|Gene name |Chimera report|
        |---|---|---|
        |79678|5426|POTENTIAL MULTIPLE PARALOGS PRESENT IN SUPERCONTIG
        |79678|5921|POTENTIAL MULTIPLE PARALOGS PRESENT IN SUPERCONTIG
        |79678|6036|POTENTIAL MULTIPLE PARALOGS PRESENT IN SUPERCONTIG


   Each sample subfolder contains additional subfolders for each target gene. Within each gene folder HybPiper-RBGV generates the following files:

   - `<sample_name>_interleaved.fastq`. A file of interleaved paired-end reads mapped to this target sequence, in `.fastq` format. Used if the pipeline flag `--merged` is [provided][8]. 

   Finally, each gene folder contains yet another subfolder, named according to the sample name. Within this subfolder, HybPiper-RBGV generates the following files (if required for sample/gene analysis):

   - `CJJ_supercontig.fasta`. A `.fasta` file containing a nucleotide 'supercontig' sequence, generated following any necessary contig range extractions to remove overlaps between contig termini. Used as a reference for [read mapping to detect putative chimera sequences][6]. [CJJ: rename this file to `RBGV_supercontig.fasta`]
   - `CJJ_supercontig.sam`. An alignment file in `.sam` format (see [here][7]), generated by mapping pair-end interleaved reads against the `CJJ_supercontig.fasta` reference using BBmap, with the settings `pairedonly=t mappedonly=t maxindel=0 strictmaxindel=t nodisk=t subfilter={subfilter} ambiguous=toss`. Note that the `subfilter` value default is `7`, but this is user adjustable with the pipeline parameter `--bbmap_subfilter <int>`.  [CJJ: rename this file to `RBGV_supercontig.sam`]
   - `CJJ_supercontig_properPair.sam`. The `CJJ_supercontig.sam` file above filtered to only contain reads that mapped as proper pairs. Redundant and will be removed in future versions.
   - `diagnostic_reads.sam`. An alignment file in `.sam` format comprising the `CJJ_supercontig.sam` file filtered to remove read pairs except those fitting the discordant pair thresholds (see [here][6]). [CJJ: rename this file to `RBGV_diagnostic_reads.sam`] 
   - `genes_with_supercontigs.csv`. A comma-separated-values file containing supercontig information. This file is collated for all genes into the `<sample_name>_genes_with_supercontigs.csv` file described above.


- **`05_visualise`**

  This folder contains:
  - `seq_lengths.txt`. A tab-separated-values text file of sequence lengths for all target genes, output by the HybPiper script `get_seq_lengths.py`.
  - `heatmap.png`. A heatmap image in `.png` format showing gene recovery and length per sample, output by the HybPiper script `gene_recovery_heatmap_ggplot.R`. 


- **`06_summary_stats`**

  This folder contains:
  - `stats.txt`. A tab-separated-values text file containing statistics on the HybPiper-RBGV run, output from the (modified) HybPiper script `hybpiper_stats.py`. For example:  

     |Name|NumReads|ReadsMapped|PctOnTarget|GenesMapped|GenesWithContigs|GenesWithSeqs|GenesAt25pct|GenesAt50pct|GenesAt75pct|Genesat150pct|ParalogWarnings|GenesWithoutSupercontigs|GenesWithSupercontigs|GenesWithTrimmedSupercontigs_subset|GenesWithSupercontigSkipped|GenesWithPotentialParalogsInSupercontig
     |----|--------|-----------|-----------|-----------|----------------|-------------|------------|------------|------------|-------------|---------------|------------------------|---------------------|-----------------------------------|---------------------------|---------------------------------------|
     |79679|646672|109297|0.169|50|312|312|297|257|183|0|38|174|138|126|0|21
     |79678|624968|119286|0.191|351|317|316|310|269|202|0|44|169|147|136|0|26

     Most of the columns in the table are described in the original HybPiper tutorial [here][2]. Columns that are new to HybPiper-RBGV are:
     - *GenesWithoutSupercontigs*. The number of genes that did **not** require a supercontig approach to generate a locus sequence, as there was a single contig longer than the length threshold (90%). Applies if the flag `--nosupercontigs` is **not** used. 
     - *GenesWithSupercontigs*. The number of genes that **did** require a supercontig approach to generate a locus sequence.
     - *GenesWithTrimmedSupercontigs_subset*. The number of genes that **did** require a supercontig approach to generate a locus sequence, and **did** require at least one of the constituent contigs to be trimmed to remove overlapping termini between contig hits against the reference protein query. 
     - *GenesWithSupercontigSkipped*. When the `--nosupercontigs` is provided, the number of genes that would otherwise have had supercontigs created.
     - *GenesWithPotentialParalogsInSupercontig*. The number of genes flagged as potentially [chimeric][1]; such genes are **not** present in the `.fasta` files in results subfolder `12_paralogs_noChimeras`.  

     Note: When mapping reads to targets using BLASTx instead of BWA, HybPiper currently doesn't generate values for the `NumReads` or `PctOnTarget` columns, and will display `NA` instead.

   - A folder for each sample e.g. `79678` containing:
      - `79678_genes_with_supercontigs.csv`. A comma-separated-values file collated from per-gene supercontig reports. See above for a more complete description. 
      - `79678_supercontigs_with_discordant_reads.csv`. A comma-separated-values file collated from per-gene supercontig discordant_reads reports. See above for a more complete description.


- **`07_sequences_dna`**

   This folder contains a nucleotide `.fasta` file for each gene in your target file, here with the suffix `*.FNA`. Each file contains the 'main' nucleotide sequence selected by HybPiper for this gene for all samples (where available). These sequences are not aligned. 


- **`08_sequences_aa`**

   This folder contains an amino-acid `.fasta` file for each gene in your target file, here with the suffix `*.FAA`. Each file contains a protein translation of the 'main' nucleotide sequence selected by HybPiper for this gene for all samples (where available). These sequences are not aligned. 


- **`09_sequences_intron`**

   If the pipeline was run with the `--run_intronerate` flag, this folder contains `*.intron.fasta` files for each gene in your target file. Each file contains putative introns from each sample, as recovered by the HybPiper script `intronerate.py` (see [here][4]) followed by the script `retrieve_sequences.py` with the [option][5] `intron`. Manually review and use with caution.


- **`10_sequences_supercontig`**

   If the pipeline was run with the `--run_intronerate` flag, this folder contains `*.supercontig.fasta` files for each gene in your target file. Each file contains a 'supercontig' from each sample, as recovered by the HybPiper script `intronerate.py` (see [here][4]) followed by the script `retrieve_sequences.py` with the [option][5] `supercontig`. Manually review and use with caution.


- **`11_paralogs`**

   This folder contains a nucleotide `*.paralogs.fasta` file for each gene in your target file. Each file contains the same sequences found in folder `07_sequences_dna`, along with any additional sequences that HybPiper has flagged as putative paralogs. If such putative paralogs are present for a given sample, the `.fasta` header of the 'main' sequence selected by HybPiper will contain the suffix `.main`, whereas paralog sequence header will have the suffix `.0`, `.1` etc. For example:

       >79679.0 NODE_1_length_1884_cov_18.097952,UMUL-7324,0,231,91.34,(+),422,1471
       ATGATGATGTGAGGTATGAGTGTGAAGAACTTTGATCCAGTCCGACATGCTGGAAGA...
       >79679.main NODE_2_length_1613_cov_13.093099,UMUL-7324,0,231,93.07,(+),171,1229
       ATGATGATGAGAGGTATGAGTGTGAAGAACTTTGATCCAGTCCGATATTCTGGGAGA...
       >79678.main NODE_1_length_1937_cov_18.187097,UMUL-7324,0,231,92.21,(+),372,1431
       ATGATGATGAGAGGTATGAGTGTGAAGAACTTTGATCCAGTCCGATATTCTGGGAGA...
       >79678.1 NODE_2_length_1636_cov_16.651700,UMUL-7324,13,231,88.07,(-),1400,453
       GTCCGATATGCTGGAAGATGGTTCGAGGTAGCTTCCCTTAAACGTGGGTTTGCTGGT...
  
   Note that the text following the space in the fasta headers (e.g. `NODE_1_length_1884_cov_18.097952,UMUL-7324,0,231,91.34,(+),422,1471`) corresponds to the sequence description, and is not part of the sequence name. It includes the SPAdes contig name, and details from Exonerate searches conducted as part of the HybPiper pipeline. You can ignore this information in this case. 


- **`12_paralogs_noChimeras`**

  As described [here][1], this folder contains the same files/sequences as found in folder `11_paralogs`, but with putative chimeric sequences removed.


[1]: https://github.com/chrisjackson-pellicle/HybPiper-RBGV/wiki/Additional-pipeline-features-and-details#detection-of-putative-chimeric-contigs "Link to Additional-pipeline-features-and-detail Wiki sub-heading"
[2]: https://github.com/mossmatters/HybPiper/wiki/Tutorial#summary-statistics "Link to original HybPiper tutorial"
[3]: https://github.com/mossmatters/HybPiper/wiki#results-and-output-files "Link to original HybPiper Wiki entry results-and-output-files"
[4]: https://github.com/mossmatters/HybPiper/wiki/Introns "Link to original HybPiper Wiki entry Introns"
[5]: https://github.com/mossmatters/HybPiper/wiki/Tutorial#retrieving-sequences "Link to original HybPiper Wiki entry retrieving-sequences"
[6]: https://github.com/chrisjackson-pellicle/HybPiper-RBGV/wiki/Detecting-putative-chimeric-loci-sequences "Link to Wiki entry Detecting-putative-chimeric-loci-sequences"
[7]: https://samtools.github.io/hts-specs/SAMv1.pdf "Link to SAM specification pdf"
[8]: https://github.com/chrisjackson-pellicle/HybPiper-RBGV/wiki/Additional-pipeline-features-and-details#merging-reads-prior-to-spades-assembly "Link with Wiki subheading merging-reads-prior-to-spades-assembly"
[9]: https://github.com/chrisjackson-pellicle/HybPiper-RBGV/wiki/Additional-pipeline-features-and-details#combining-read-files-for-samples-run-across-multiple-lanes "Link to Wiki section combining-read-files-for-samples-run-across-multiple-lane"