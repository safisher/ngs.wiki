## Module: BLAST

Randomly samples the raw reads file 5,000 times and then blasts those reads against the neucleotide database. The resulting species mappings are summarized in the file 'sampleID.blast.stats.txt'.

<pre>
Usage:
	ngs.sh blast -p numProc -s species sampleID
Input:
	sampleID/orig/unaligned_1.fq
Output:
	sampleID/blast/blast.txt (blast output)
	sampleID/blast/sampleID.blast.stats.txt (species hit counts)
Requires:
	blastn ( ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/ )
	randomSample.py ( https://github.com/safisher/ngs )
	parseBlast.py ( https://github.com/safisher/ngs )
Options:
	-p numProc - number of cpu to use
	-s species - expected species
</pre>

Run blast on 5000 reads randomly sampled from orig/unaligned_1.fq. The output is put in a directory called 'blast'. The speciesCounts.txt file contains number of reads mapping to each species (mouse, rat, human, bacteria, fly, zebra fish, yeast, ERCC).

Blast paramters used:
<pre>
num_descriptions: 10 num_alignments: 10 word_size: 15 gapopen: 3 gapextend: 1 evalue: 1e-15
</pre>
