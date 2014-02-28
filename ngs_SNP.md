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
	-r reference fasta file (default: /lab/repo/resources/snp/species.fa)
	-chrSize chromosome size file (default: /lab/repo/resources/snp/species.sizes)
	-s species - species from repository: /lab/repo/resources/snp
</pre>

Run SNP calling on the sorted bam file (ie sampleID/bowtie). Output is placed in the directory sampleID/snp.
