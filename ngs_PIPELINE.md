## Module: PIPELINE

This module will run a single dataset through the various analysis modules. The modules used are currently hardcoded in the ngs_PIPELINE.sh file.

<pre>
Usage:
	ngs.sh pipeline -p numProc -s species [-se] sampleID
Input:
	see individual commands
Output:
	see individual commands
Requires:
	see individual commands
OPTIONS:
	-p numProc - number of cpu to use.
	-s species - species from repository: /lab/repo/resources.
	-se - single-end reads (default: paired-end)
</pre>

This will run init, fastqc, blast, trim, star, post, htseq, blastdb, and rsync.


