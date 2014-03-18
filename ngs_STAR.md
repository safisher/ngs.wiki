## Module: STAR

This module will run the STAR aligner. The STAR alignment program must be installed separately (see Requires below).

<pre>
Usage:
	ngs.sh star [-i inputDir] -p numProc -s species [-se] sampleID
Input:
	sampleID/INPUTDIR/unaligned_1.fq
	sampleID/INPUTDIR/unaligned_2.fq (paired-end reads)
Output:
	sampleID/star/STAR.bam (all alignments)
	sampleID/star/STAR_Unique.bam (uniquely aligned reads)
Requires:
	STAR ( http://code.google.com/p/rna-star )
	samtools ( http://samtools.sourceforge.net/ )
Options:
	-i inputDir - location of source files (default: trim).
	-p numProc - number of cpu to use.
	-s species - species from repository: /lab/repo/resources/star.
	-se - single-end reads (default: paired-end)
</pre>

Runs STAR using the trimmed files from sampleID/trim. Output is stored in sampleID/star. The STAR stats file (Log.final.out) is renamed sampleID.star.stats.txt. STAR is run on a single machine using numProc number of cores on that machine. Depending on the size of the genome, it is recommended that the machine have at least 32 GB RAM.

STAR options used: --genomeLoad LoadAndRemove --outReadsUnmapped Fastx
