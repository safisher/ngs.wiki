## Module: BOWTIE

Align untrimmed reads using Bowtie.

<pre>
Usage:
	ngs.sh bowtie -p numProc -s species [-se] sampleID
Input:
	sampleID/orig/unaligned_1.fq
	sampleID/orig/unaligned_2.fq (paired-end reads)
Output:
	sampleID/bowtie/bowtie-sorted.bam
	sampleID/bowtie/stats.txt
Requires:
	bowtie ( http://bowtie-bio.sourceforge.net/index.shtml )
	samtools ( http://samtools.sourceforge.net/ )
Options:
	-p numProc - number of cpu to use
	-s species - species from repository: /lab/repo/resources/bowtie
	-se - single-end reads (default: paired-end)

Run bowtie on the original, untrimmed data (ie sampleID/orig). Output
is placed in the directory sampleID/bowtie.  </pre>