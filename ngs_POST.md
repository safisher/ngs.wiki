## Module: POST

This module will compress all fastq files in the specified directory.

<pre>
Usage:
	ngs.sh post [-i inputDir] sampleID
Input:
	sampleID/INPUTDIR/unaligned_1.fq
	sampleID/INPUTDIR/unaligned_2.fq (paired-end reads)
Output:
	sampleID/INPUTDIR/unaligned_1.fq.gz
	sampleID/INPUTDIR/unaligned_2.fq.gz (paired-end reads)
Options:
	-i - directory containing fastq files to be compressed with gzip (default: sampleID/trim).
</pre>

Compresses all files that end with 'fq'. For example the unaligned_1.fq file in the trim directory will be compressed with gzip and renamed unaligned_1.fq.gz.

