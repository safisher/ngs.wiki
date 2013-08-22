## Module: INIT

This module will extract the raw reads file(s) from a repository and prepare them for processing.

<pre>
Usage:
	ngs.sh init [-se] sampleID
Input:
	raw/sampleID/*R1*.gz
	raw/sampleID/*R2*.gz (paired-end reads)
Output:
	sampleID/orig/unaligned_1.fq
	sampleID/orig/unaligned_2.fq (paired-end reads)
Options:
	-se - single-end reads (default: paired-end)
</pre>

Expects a directory called 'raw' that contains a subdirectory with demultiplexed reads. The subdirectory's name should be the sample ID. The demultiplexed reads need to be gzipped. The files containing the first reads need to include 'R1' in their filenames and the second read files need to contain 'R2' in the filenames.

This will uncompress the raw files and place them in a subdirectory called 'orig'. Output files are named 'unaligned_1.fq' (first reads) and 'unaligned_2.fq' (second reads). Only unaligned_1.fq will be generated in the case of single-end reads.  
