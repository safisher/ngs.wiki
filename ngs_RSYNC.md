## Module: RSYNC

This module will copy all processed files and log file to the analyzed directory in the data repository. The data will be placed in a subdirectory in the analyzed directory with the sample ID being the name of the subdirectory.

<pre>
Usage:
	ngs.sh rsync sampleID
Output
	all subdirectories in sampleID except 'orig' are copied to analyzed\sampleID
</pre>

Copies all data to the analyzed directory. Does not copy sampleID/orig directory. Rsync is run twice as a consistency check.
