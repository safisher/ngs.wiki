## Module: BLASTDB

This module will generate a Blast database using the raw (untrimmed) reads. The sampleID will be used as the name for the Blast database.

<pre>
Usage:
	ngs.sh blastdb [-se] sampleID
Input:
	sampleID/orig/unaligned_1.fq
	sampleID/orig/unaligned_2.fq (paired-end reads)
Output:
	sampleID/blastdb/*
Requires:
	makeblastdb ( ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/ )
Options:
	-se - single-end reads (default: paired-end)
</pre>

Generates blast database from reads.
