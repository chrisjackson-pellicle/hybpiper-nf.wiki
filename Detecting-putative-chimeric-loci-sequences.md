[[https://github.com/chrisjackson-pellicle/HybPiper-RBGV/blob/98235c967b24668a963c1ebf7d6809d23222f2fe/hybpiper-rbgv-read-mapping.jpg|HybPiper-RBGV chimera detection]]


By default, in cases where a single SPAdes contig covering most of a target locus isn't recovered for a given sample/gene, HybPiper will attempt to reconstruct as much sequence as possible by stitching together multiple contigs corresponding to different regions of the locus. During this process is creates 'supercontigs'; see the [figure][1] at the mossmatters Wiki for a more detailed explanation.

In an effort to detect cases where supercontig creation results in a chimeric final locus sequence (i.e. derived from stitching together coding sequence from different paralogs), the `hybpiper-rbgv-pipeline.nf` pipeline performs the read-mapping approach shown in the figure above. The example illustrated involves the following steps:


- 1. A pool of paired-end reads is assigned to a given sample/gene and used as input to a SPAdes assembly. Ideally this would produce a single contig corresponding to the full length of the target sequence. However, depending on read-depth and exon size for the given sample/gene, it's more likely that more than one contig is produced, and these can correspond to different regions of the gene (e.g. the 5' half and the 3' half, as shown in step **ii)**).

- 2. SPAdes assembly generates two contigs corresponding to the 5' and 3' ends of the target sequence. These could be derived from the same paralog, or different paralogs (or indeed alleles). 

- 3. HybPiper generates a 'supercontig' (details are simplified for illustrative purposes), concatenating the contigs derived from different paralogs.

- 4. The pool of paired-end reads assigned to the sample/gene is mapped back to the supercontig. Only cases where both members of a pair map are allowed, and only a given number of base mismatches between a read and the supercontig are kept (default is 7, see below). 


CJJ TO FIX: Read edit distance from SAM file. If one read is a perfect match but the other is above a given cutoff (default 5), that read pair is recorded as 'discordant' If the supercontig has above a given threshold of discordant read pairs (default 5), the sample/gene sequence is logged as a putative chimera.
 


`--bbmap_subfilter <int>`

`--discordant_reads_edit_distance <int>`

`--discordant_reads_cutoff <int>`


## Caveats, limitations and assumptions (W.I.P)

- Read mapping can only detect putative chimeric sequences when SPAdes contigs contributing to the supercontig are equal to or longer than the read length. Even if a contig is above this threshold, the shorter the contig the less likely it is to have sufficient numbers of reads mapped to it to flag the sequence and a putative chimera. 

- When a SPAdes assembly is performed for a given sample/gene, the input reads potentially comprise a pool of reads derived from different paralogs and alleles. SPAdes can not definitively distinguish between these read sub-sets, and so even with a single output contig might be a chimera of e.g. different alleles; this has the potential to result is both false positive and false negative supercontig chimera detection when using a read-mapping approach as described.

- If the region of each contig (in the example above) flanking the site of concatenation are identical in each paralog, and this combined length is greater than the read library length, no discordant read-pairs will be found, even of the two contibuting contig are derived from paralogs that differ beyond the flanking regions. 

[1]: https://github.com/mossmatters/HybPiper/wiki "Link to mossmatter HybPiper Wiki"

