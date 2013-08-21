The Ancillary directory contains files that are not required by any modules provided herein although thay may be helpful to prepare files for use with the pipeline and/or process files after pipeline processing.

***

### trimReads.py

<pre>
usage: trimReads.py [-h] [-v] [-p] [-m MIN_LEN] [-c3 NUM_CUT_3] [-c5 NUM_CUT_5] [-rN] [-rAT REMOVE_AT] [-c CONTAMINANTS_FA] -f FORWARD_FQ [-r REVERSE_FQ] -o OUTPUT_PREFIX

Trim NGS reads (requires Python 2.7 or later).

optional arguments:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -p, --padPaired       Pad paired reads so that they are the same length after trimming all trimming has occured. N's will be added to the 3' end with '#' added to the quality score for each N that is added. This will not do anything for single-end reads. (default: no)
  -m MIN_LEN, --minLen MIN_LEN
                        Minimum size of trimmed read. If trimmed beyond minLen, then read is discarded. If read is paired then read is replaced with N's, unless both reads in pair are smaller than minLen in which case the pair is discarded. (default: no minimum length)
  -c3 NUM_CUT_3, --cut3 NUM_CUT_3
                        number of bases to remove from 3' end of read. Truncating reads does not count toward trimming totals. This happens prior to the removing of N's and hence prior to contaminant trimming. (default: 0)
  -c5 NUM_CUT_5, --cut5 NUM_CUT_5
                        number of bases to remove from 5' end of read. Truncating reads does not count toward trimming totals. This happens prior to the removing of N's and hence prior to contaminant trimming. (default: 0)
  -rN, --removeNs       remove N's from both ends of the read. This trimming happens before contaminant trimming. (default: no)
  -rAT REMOVE_AT, --removePolyAT REMOVE_AT
                        length of 3' poly-A and 5' poly-T to remove from the respective ends of the read. If all poly A/T is to be removed then the value should be equal to or greater than the length of the read. A minimum of ten A's or ten T's must exist in order for this trimming to
                        happen, regardless of the trimming length; that is, poly-A and poly-T fragments are defined as being at least 10 nt in length. A sequences of A's or T's are ignored. This trimming happens after contaminant trimming. (default: no trimming)
  -c CONTAMINANTS_FA    fasta-like file containing list of contaminants to trim from the 3' end of the read
  -f FORWARD_FQ         fastq file with reads to be trimmed
  -r REVERSE_FQ         second read with paired-end reads. This file is not present for single-end reads.
  -o OUTPUT_PREFIX      prefix for output file(s). A '_1' will be appended to the forward reads output file and if paired reads then a '_2' will be appended to the reverse reads file. Output files similarly named and with the suffix '.disc.txt' will be created to store the fastq headers for
                        reads shorter than the minimum length threshold after trimming.

Trimming will happen in the following order depending on which options are selected:
	1. Cut 3' end of read.
	2. Cut 5' end of read.
	3. Remove N's from both ends.
	4. Process contaminants file, removing contaminants based on their order in the contaminants file.
	5a. Single-end: discard read if shorter than the minimum length.
	5b. Paired-end: if only one of the paired reads is shorter than the minimum length, then replace that read's sequence with N's and replace that read's quality scores with #. If both paired reads are shorter than the minimum length, then discard the read pair.
	6. Pad paired reads with N's so that they are both the same length. For every N that is added, also add a # to the quality score.
	7. Add "L:X" to the read header with X being the new length of the sequence (including any N's that were added to the sequence).

Contaminants file (fasta-like file):
	1. Sequences must be on a single line (ie can't contain line breaks).
	2. No blank lines in file.
	3. Sequence header is space delimited list of options that begins with a '>' (similar to fasta files). Option names and values should be separated by a colon. 
		 Example header "> name:oligo end:3 size:10 windows:5"
	4. Options:
		 * name: this option is required for every sequence
		 * method: there are three trimming methods (0 = full contaminant, 1 = mapped contaminant, 2 = identity based). (default 2)
			 0. Full contaminant trimming means that when a k-mer is mapped then it is expected that the entire contaminant mapped and the read is trimmed accordingly. For example lets assume we have a k-mer that is located 4 bases from the 5' end of a contaminant. If that k-mer maps then we would shift where we trim the read by 4 bases in the direction of the 5' end of the read. We would then remove all bases from that position to the 3' end of the read, regardless of the additional bases mapped to the contaminant.
			 1. Mapped contaminant trimming means that when a k-mer is mapped then we extend the mapping and trimmed accord to the mapping. For example lets assume we have a k-mer that is located 4 bases from the 5' end of a contaminant. If that k-mer maps then we would extend the mapped region one base at a time, in the 5' direction until we found a base that didn't map. We would then trim from that postion to the 3' end of the read.
			 2. If a k-mer maps to the read then the location of the mapping is used to anchor the contaminant to the read. The percent and total identity between the contaminant and the read is computed. If both the percent and total identity are above a user-defined threshold then the read is trimmed from the beginning of the contaminant to the 3' end of the read. If not then the read is not trimmed.
		 * size: size of k-mer (default 7)
		 * windows: how many k-mers to seek. can not be larger than (contaminant length - k-mer). (default 6)
		 * percentIdentity: percent identity threshold for trimming method 2 (0.0 < percentIdentity <= 1.0). (default 0.9)
		 * totalIdentity: total identity threshold for trimming method 2. If this is less than the k-mer size then it will have no impact on trimming. (default 16)
</pre>