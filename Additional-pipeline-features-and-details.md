## Trimming input reads using Trimmomatic

If supplying a folder of either paired-end OR single-end reads, users can optionally choose to trim their reads using the software [Trimmomatic][1], by using the flag `--use_trimmomatic`. 

- At this stage, reads will be trimmed using the `TruSeq3` primers as provided with the Trimmomatic download i.e. those in the file `TruSeq3-PE-2.fa` (paired-end reads) or `TruSeq3-SE.fa` (single-end reads). Let me know if additional primer sets would be useful. 

- If the flag `--use_trimmomatic` is used while providing paired-end reads, SPAdes assemblies will be run with forward and reverse trimmed reads, as well as a concatenated file of single-end orphaned reads (the latter referring to reads with a mate that did not pass the Trimmomatic filtering. 

- The default parameters for the Trimmomatic run are:

      ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10:1:true LEADING:3 TRAILING:3  SLIDINGWINDOW:4:20 MINLEN:36

      For paired-end reads OR

      ILLUMINACLIP:TruSeq3-SE.fa:2:30:10:1:true LEADING:3 TRAILING:3  SLIDINGWINDOW:4:20 MINLEN:36

- These parameters can be changed using the `hybpiper_pipeline_v1_7.nf` pipeline options:

      --trimmomatic_leading_quality <int>
      --trimmomatic_trailing_quality <int>
      --trimmomatic_min_length <int>
      --trimmomatic_sliding_window_size <int>
      --trimmomatic_sliding_window_quality <int>

## Using BLASTx `[RECOMMENDED]` to map reads rather than BWA

Describe increased sensitivity, increased contig recovery (presence and/or length).

Describe flags `--use_blastx`, `--translate_target_file_for_blastx` and `--blastx_evalue <value>`.

## Reducing the coverage cut-off for SPAdes assembly

Describe `--cov_cutoff <int>` flag, and pros and cons of altering the default of 8. 


## Running the pipeline with the `--nosupercontigs` flag

By default, in cases where a single SPAdes contig covering most of a target locus ***isn't*** recovered for a given sample/gene, HybPiper will attempt to reconstruct as much sequence as possible by stitching together multiple contigs corresponding to different regions of the locus. During this process is creates 'supercontigs'; see the [figure][2] at the `mossmatters` Wiki for a general overview.

This approach is not without its downsides, particularly for samples that have high levels of paralogy. In such cases, creating 'supercontigs' can result in contigs from different paralogs being stitched together, resulting in 'chimeric' loci sequences. This potentially results in reduced phylogenetic resolution or misleading results. The `hybpiper_pipeline_v1_7.nf` pipeline allows the optional  flag `--nosupercontigs`. When provided, 'supercontigs' will not be constructed and only the single longest contig will be returned for each sample/gene. **Note:** In cases where your target file corresponds to multi-exon genes with long introns, running the pipeline with the `--nosupercontigs` can dramatically reduce the total loci sequence length recovered. 


## Detection of putative chimeric contigs

As described [above](#running-the-pipeline-with-the---nosupercontigs-flag), HybPiper can occasionally construct chimeric sequences for a given locus by stitching together contigs corresponding to different paralogs. 

The `hybpiper_pipeline_v1_7.nf` pipeline implements a (currently very rough and not very sensitive) method to detect such putative chimeras. Details, including the effect of pipeline parameters `--discordant_reads_edit_distance <int>` and `--discordant_reads_cutoff <int>`, are described [here][3].

After running the pipeline and recovering putative paralog sequences, all 'main' loci sequences (regardless of whether they've been flagged as putative chimeras or not), together with putative paralogs are recovered and are available as per-target `.fasta` files in results subfolder `11_paralogs`.

The results subfolder `12_paralogs_noChimeras`, on the other hand, contains the same data as folder `11_paralogs` except putative chimera sequences have been removed.


## Adjusting sensitivity of paralog detection

Describe default method.

Describe `--paralog_warning_min_len_percent` flag.

## Merging reads prior to SPAdes assembly

Describe use case with short library insert size.

Describe `--merged` flag.

## Managing computing resources

Describe the `--num_forks <int>` flag.

Describe editing the `hybpiper_v1_7.config` file to adapt the pipeline to local and HPC environments.


[1]:http://www.usadellab.org/cms/?page=trimmomatic "Link to Trimmomatic website"
[2]:https://github.com/mossmatters/HybPiper/wiki "Link to mossmatters HybPiper wiki"
[3]:https://github.com/chrisjackson-pellicle/HybPiper-RBGV/wiki/Detecting-putative-chimeric-loci-sequences "Link to method description for detecting putative chimeras"