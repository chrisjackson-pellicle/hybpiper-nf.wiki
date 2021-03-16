## Trimming input reads using Trimmomatic

If supplying a folder of either paired-end OR single-end reads, users can optionally choose to trim their reads using the software [Trimmomatic][1], by using the flag `--use_trimmomatic`. 

- At this stage, reads will be trimmed using the `TruSeq3` primers as provided with the Trimmomatic download i.e. those in the file `TruSeq3-PE-2.fa` (paired-end reads) or `TruSeq3-SE.fa` (single-end reads). Let me know if additional primer sets would be useful. 

- If the flag `--use_trimmomatic` is used while providing paired-end reads, SPAdes assemblies will be run with forward and reverse trimmed reads, as well as a concatenated file of single-end orphaned reads (the latter referring to reads with a mate that did not pass the Trimmomatic filtering. 

- The default parameters for the Trimmomatic run are:

      ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10:1:true LEADING:3 TRAILING:3  SLIDINGWINDOW:4:20 MINLEN:36

      For paired-end reads OR

      ILLUMINACLIP:TruSeq3-SE.fa:2:30:10:1:true LEADING:3 TRAILING:3  SLIDINGWINDOW:4:20 MINLEN:36

- These parameters can be changed using the hybpiper_pipeline_v1_7.nf  script options:

      --trimmomatic_leading_quality <int>
      --trimmomatic_trailing_quality <int>
      --trimmomatic_min_length <int>
      --trimmomatic_sliding_window_size <int>
      --trimmomatic_sliding_window_quality <int>

## Running the pipeline with the `--nosupercontigs` flag

By default, in cases where a single SPAdes contig covering most of a target locus ***isn't*** recovered for a given sample/gene, HybPiper will attempt to reconstruct as much sequence as possible by stitching together multiple contigs corresponding to different regions of the locus. During this process is creates 'supercontigs'; see the [figure][2] at the `mossmatters` Wiki for a general overview.

This process is not without risks, particularly for samples that have high levels of paralogy. In such cases, creating 'supercontigs' can result in contigs from different paralogs being stitched together, potentially resulting in reduced phylogenetic resolution or misleading results. The `hybpiper_pipeline_v1_7.nf` pipeline allows the optional  flag `--nosupercontigs`. When provided, 'supercontigs' will not be constructed and only the single longest contig will be returned for each sample/gene. **Note:** In cases where your target file corresponds to mutli-exon genes with long introns, running the pipeline with the `--nosupercontigs` can dramatically reduce the total loci sequence length recovered. 


## Detection of putative chimeric contigs

- Description of HybPiper 'super-contig' approach, and potential issues


[1]:http://www.usadellab.org/cms/?page=trimmomatic "Link to Trimmomatic website"
[2]:https://github.com/mossmatters/HybPiper/wiki "Link to mossmatters HybPiper wiki"