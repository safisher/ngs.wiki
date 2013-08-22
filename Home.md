## ngs: Next Generation Sequencing Pipeline

ngs is designed to automate the processing of next generation sequencing data. The master script ngs.sh is used to run the various 'modules' (aka 'commands') that perform individual tasks. Each module should perform a single task. The module name (uppercase) is the command name (lowercase). So for example the 'ngs_INIT.sh' file contains the code for the 'INIT' module that will perform the 'init' command. While the module files end in '.sh', then are not meant to be run outside of the ngs.sh script.

Current modules:

* [[HELP|ngs_HELP]]: expanded help for other modules
* [[INIT|ngs_INIT]]: prepare read file(s) for processing
* [[FASTQC|ngs_FASTQC]]: run FastQC
* [[BLAST|ngs_BLAST]]: run blast on randomly sampled subset of reads
* [[BOWTIE|ngs_BOWTIE]]: run bowtie on untrimmed reads
* [[TRIM|ngs_TRIM]]: trim adapter and poly-A/T contamination
* [[RUMALIGN|ngs_RUMALIGN]]: run RUM on trimmed reads
* [[RUMSTATUS|ngs_RUMSTATUS]]: get status of RUM run
* [[POST|ngs_POST]]: clean up RUM and trimmed data
* [[BLASTDB|ngs_BLASTDB]]: create blast database from reads
* [[HTSEQ|ngs_HTSEQ]]: run HTSeq on unique mappers from RUM
* [[RSYNC|ngs_RSYNC]]: copy data to analyzed directory
* [[STAR|ngs_STAR]]: run STAR on trimmed reads
* [[STATS|ngs_STATS]]: print stats from blast, trimming and STAR
* [[PIPELINE|ngs_PIPELINE]]: run full pipeline
* [[VERSION|ngs_VERSION]]: print version information
* TEMPLATE: this is an empty module that can be used as an example to build new modules

Modules can be run on their own, although modules may depend on the output from other modules. For example, the INIT module places the raw read files in a directory called 'orig'. The TRIM module, by default, uses the read files from the 'orig' directory and places the trimmed read files in a directory called 'trim'. The STAR module uses the reads from the 'trim' directory and hence is expected to run after TRIM. 

The PIPELINE module is effectively a meta-module and runs the following modules: init, fastqc, blast, trim, star, post, blastdb, htseq, rsync

The expanded help for each module documents the input files, output files, and required programs needed for that module to function. To view the expanded help for a module use the HELP command. For example to get help on the BLAST module: ngs.sh help blast

***

### Data Repository Structure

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

***

### Additional Documentation

#### Ancillary Files

The Ancillary directory contains files that are not required by any modules provided herein although thay may be helpful to prepare files for use with the pipeline and/or process files after pipeline processing.

#### Notes and Requirements

Only tested on Linux OS. Will likely work on a Mac. May work on Windows with Cygwin.

#### [[To Do|ToDo]]

***

### No Warranty

Unless otherwise noted in the individual applications, the following disclaimer applies to all applications provided herein.

There is no warranty to the extent permitted by applicable law. Except when otherwise stated in writing the copyright holders and/or other parties provide these applications "as is" without warranty of any kind, either expressed or implied, including, but not limited to, the implied warranties of merchantability and fitness for a particular purpose. The entire risk as to the quality and performance of these applications, and data is with you. Should these applications or data prove defective, you assume the cost of all necessary servicing, repair or correction.

In no event unless required by applicable law or agreed to in writing will any copyright holder, or any other party who may modify and/or redistribute these applications as permitted above, be liable to you for damages, including any general, special, incidental or consequential damages arising out of the use or inability to use these applications and data (including but not limited to loss of data or data being rendered inaccurate or losses sustained by you or third parties or a failure of these applications and data to operate with any other programs), even if such holder or other party has been advised of the possibility of such damages.
