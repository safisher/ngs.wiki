## Module: RMDUP

This module will remove duplicate reads.

<pre>
Usage:
	ngs.sh rmdup [-i inputDir] [-se] sampleID
Input:
	sampleID/inputDir/unaligned_1.fq
	sampleID/inputDir/unaligned_2.fq (paired-end reads)
Output:
	sampleID/rmdup/unaligned_1.fq
	sampleID/rmdup/unaligned_1.fq
 	sampleID/rmdup/sampleID.rmdup.stats.txt
Requires:
	removeDuplicates.py
Options:
	-i inputDir - location of source files (default: init).
	-se - single-end reads (default: paired-end)
</pre>

Remove duplicate reads. This is very RAM intensive, requiring up to twice the input file size in RAM.
