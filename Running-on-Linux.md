**NOTE:** the following was tested with:

- Nextflow version 20.04.1 build 5335 (does **NOT** work with version 19.01.0)
- Java version openjdk 11.0.8-internal 2020-07-14

To run the `hybpiper-rbgv-pipeline.nf` pipeline on a Linux system, all you need to install is [Nextflow][1] (requires Java version 8 or later) and [Singularity][2] version 3.2 or later (it might work with earlier versions on Singularity, but I haven’t tested it).


1.  I recommend installing Singularity by compiling it from source code and installing as root. For instructions on how to do this, see [here][5]. Although you can install Singularity via the package manager [conda][3], the conda version has some restrictions that can cause problems on some Linux distributions (for further reading, see [here][6] and [here][7]).
  
2.  Once Singularity is installed, you can download the HybPiper-Yang-and-Smith Singularity container (file size 2.7 GB) using the command:

    `singularity pull library://chrisjackson-pellicle/collection/hybpiper-yang-and-smith-rbgv:latest`

    NOTE that the snippet `:latest` in the download command refers to the `tag` of the most up-to-date version of this container. When downloaded in this way, Singularity will automatically change the name of the container to `hybpiper-yang-and-smith-rbgv_latest.sif`.

3.  Download the HybPiper Nextflow pipeline and its associated config file by cloning this gitgub repo using the command:

    `git clone https://github.com/chrisjackson-pellicle/HybPiper-RBGV.git`

4.  Open the Nextflow config file `hybpiper-rbgv.config` and change the lines:

    `container = 'library://chrisjackson-pellicle/collection/hybpiper-yang-and-smith-rbgv:latest'` 

    ...to point towards the full path of the `hybpiper-yang-and-smith-rbgv_latest.sif` container file you’ve just downloaded to your system e.g.

    `container = 'file:///home/cjackson/hybpiper-yang-and-smith-rbgv_latest.sif'`

    NOTE the prefix `file://` before the full path name. 

    **ALTERNATIVELY**: 

    Just run the Nextflow pipeline with the config file as provided i.e. with the line 

    `container = 'library://chrisjackson-pellicle/collection/hybpiper-yang-and-smith-rbgv:latest'` 



**NOTE**: The first time the pipeline is run it will download the Singularity image to a folder in your current working directory called `singularity-images`. The downside of this approach is that if you run the script in another directory (e.g. on a different dataset), you’ll need to download the Singularity image again. So, you’re probably better off manually downloading it, and changing the config file to point towards the full path. 

You can now use the following command to view the help text for the `hybpiper-rbgv-pipeline.nf` pipeline:

    nextflow run hybpiper-rbgv-pipeline.nf -c hybpiper-rbgv.config

See full options [here][4].

You could then run the pipeline using the command e.g.:

    nextflow run hybpiper-rbgv-pipeline.nf -c hybpiper-rbgv.config --illumina_reads_directory reads_for_hybpiper --target_file Angiosperms353_targetSequences.fasta



*


[1]:https://www.nextflow.io/ "Link to Nextflow website"
[2]:https://sylabs.io/guides/3.7/admin-guide/installation.html#installation-on-linux "Link to Singularity website"
[3]:https://anaconda.org/conda-forge/singularity "Link to conda Singularity"
[4]:https://github.com/chrisjackson-pellicle/HybPiper-RBGV#nextflow-pipeline-options-and-parameters "Link to pipeline options and parameters"
[5]:https://sylabs.io/guides/3.8/user-guide/quick_start.html#quick-installation-steps "Link to Singularity install instructions"
[6]:https://sylabs.io/guides/3.6/admin-guide/installation.html#unprivileged-non-setuid-installation
[7]:https://sylabs.io/guides/3.6/admin-guide/user_namespace.html#userns
