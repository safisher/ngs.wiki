## Module: STATS

This module will print out the stats from BLAST, TRIM and either STAR or RUM. The stats will be tab delimited so they can be copy-pasted into an Excel table.

<pre>
Usage:
	ngs.sh stats [-a aligner] sampleID

Input:
	sampleID/blast/speciesCounts.txt
	sampleID/trim/stats.txt
	sampleID/star/Log.final.out (if STAR specified)
	sampleID/rum/mapping_stats.txt (if RUM specied)
Output:
	printing to console
Options:
	-a aligner - which aligner log file to parse for stats (default: star). Choices are 'star' or 'rum'.
</pre>

Prints out BLAST, TRIM, and STAR (or RUM) stats. The stats will be tab delimited so they can be copy-pasted into an Excel table. This will not write to the analysis.log file.
