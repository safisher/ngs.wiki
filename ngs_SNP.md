## Module: SNP

Run SNP calling on the sorted bam file (ie sampleID/bowtie).

<pre>
Usage:
	ngs.sh snp [-i inputDir] -r referenceFastaFile -chrSize chromosomeSizeFile -s species sampleID
Input:
	sampleID/inputDir/sampleID.sorted.bam
Output:
	sampleID/snp/sampleID.filtered.vcf
	sampleID/snp/sampleID.bigWig
Requires:
	freebayes ( https://github.com/ekg/freebayes )
	bedtools ( http://bedtools.readthedocs.org/en/latest/ )
	Kent sources ( http://genomewiki.ucsc.edu/index.php/Kent_source_utilities )
Options:
	-i inputDir - directory with unaligned reads (default: bowtie)
	-r reference fasta file
	-chrSize chromosome size file
	-s species - species from repository: /lab/repo/resources/snp
</pre>

Randomly samples the raw reads file 5,000 times and then blasts those reads against the neucleotide database. The resulting species mappings are summarized in the file 'speciesCounts.txt'.

