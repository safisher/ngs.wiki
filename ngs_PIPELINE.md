## Module: PIPELINE

This module will run a single dataset through the various analysis modules. The modules used are currently hardcoded in the ngs_PIPELINE.sh file.

<pre>
Usage:
	ngs.sh pipeline [-i inputDir] [-o outputDir] -p numProc -s species [-se] sampleID
Input:
	see individual commands
Output:
	see individual commands
Requires:
	see individual commands
OPTIONS:
	-i - parent directory containing subdirectory with compressed fastq files (default: ./raw). This is the parent directory of the sample-specific directory. The sampleID will be used to complete the directory path (ie inputDir/sampleID).
	-o - directory containing subdirectory with analysis files (default: ./analyzed). This is the parent directory of the sample-specific directory. The sampleID will be used to complete the directory path (ie outputDir/sampleID).
	-p numProc - number of cpu to use.
	-s species - species from repository: /lab/repo/resources.
	-se - single-end reads (default: paired-end)
</pre>

This will run init, fastqc, blast, trim, star, post, htseq, blastdb, and rsync. See individual modules for documentation.
