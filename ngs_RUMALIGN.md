## Module: RUMALIGN

This module will run the RUM aligner. The RUM alignment program must be installed separately (see Requires below).

<pre>
Usage:
	ngs.sh rumalign [-i inputDir] -p numProc -s species [-se] sampleID
Input:
	sampleID/INPUTDIR/unaligned_1.fq
	sampleID/INPUTDIR/unaligned_2.fq (paired-end reads)
Output:
	sampleID/rum.trim/RUM.bam (all aligned reads)
	sampleID/rum.trim/RUM_Unique.bam (uniquely aligned reads)
Requires:
	RUM ( http://cbil.upenn.edu/RUM )
	samtools ( http://samtools.sourceforge.net/ )
Options:
	-i inputDir - location of source files (default: trim).
	-p numProc - number of cpu to use.
	-s species - species from repository: /lab/repo/resources/rum2.
	-se - single-end reads (default: paired-end)
</pre>

Runs RUM using the trimmed files from sampleID/trim. Output is stored in sampleID/rum.trim directory. No non-default options are specified for RUM.
