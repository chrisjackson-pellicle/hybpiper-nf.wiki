Placeholder.

Read-mapping method and Figure. 


`--bbmap_subfilter <int>`

`--discordant_reads_edit_distance <int>`

`--discordant_reads_cutoff <int>`


## Caveats, limitations and assumptions

- Read mapping can only detect putative chimeric sequences when SPAdes contigs contributing to the supercontig are equal to or longer than the read length. Even if a contig is above this threshold, the shorter the contig the less likely it is to have sufficient numbers of reads mapped to it to flag the sequence and a putative chimera. 

- When a SPAdes assembly is performed for a given sample/gene, the input reads potentially comprise a pool of reads derived from different paralogs and alleles. SPAdes can not definitively distinguish between these read sub-sets, and so even with a single output contig might be a chimera of e.g. different alleles; this has the potential to result is both false positive and false negative supercontig chimera detection when using a read-mapping approach as described.