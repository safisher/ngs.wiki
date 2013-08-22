## Module: FASTQC

This module will run FastQC on the specified fastq files.

<pre>
Usage:
	ngs.sh fastqc [-i inputDir] [-o outputDir] sampleID
Input:
	sampleID/inputDir/unaligned_1.fq
Output:
	sampleID/outputDir/*
Requires:
	FastQC ( http://www.bioinformatics.babraham.ac.uk/projects/fastqc/ )
Options:
	-i inputDir - location of source file (default: orig).
	-i outputDir - location of output files (default: orig.fastqc).
</pre>

Run FastQC on sampleID/inputDir/unaligned_1.fq file. FastQC only uses one input file so the unaligned_1.fq file is used whether the data is single- or pair-end.
