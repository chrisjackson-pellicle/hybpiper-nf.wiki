## Running Trimmomatic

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



## Detection of putative chimeric contigs

- Description of HybPiper 'super-contig' approach, and potential issues


[1]:http://www.usadellab.org/cms/?page=trimmomatic "Link to Trimmomatic website"