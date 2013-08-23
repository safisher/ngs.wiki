The INIT and RSYNC modules are used to pull data into the pipeline and move data out of the pipeline. The pipeline can be used without these modules and the usefulness of these modules will depend on how the user stores NGS data. One scheme for storing data in a repository is as follows:

* Each NGS run is considered an experiment (ie all lanes in an Illumina flow cell)
* Each experiment is uniquely labeled and put in its own directory
* Experiment directories contain the following subdirectories: 
    - src: any 'source' data supplied by the sequencing center. This might include BCL files or Casava configuration files. This directory is not used by the pipeline.
    - raw: the fastq files, typically compressed and often split into multiple smaller files, as provided by the sequencing center. 
    - info: any sequencing files that don't fit into the other directories; for example, bioanalyzer traces. This directory is not used by the pipeline.
    - analyzed: the output files from this pipeline. 
* Raw and Analyzed directories contain a subdirectory for each sample. The sample IDs should be used to name the respective subdirectories.

![Repository Structure Image](http://kim.bio.upenn.edu/~fisher/repo2013.png)
