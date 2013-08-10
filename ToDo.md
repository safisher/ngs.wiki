   * Change RSYNC to append analysis.log rather than squash (ie don't sync the file)
   * Better documentation on how to use the pipeline and how the files relate to one another.
   * Deal with rerunning commands. Example if we run INIT twice, then what happens?
   * Allow PIPELINE to pick up where it left off. Example, if INIT, FASTQC, and BLAST directories exist, then should it start with the TRIMMING command?
   * untangle fastqc from trimming. have 2 fastqc commands, one for orig/* and one for trimAT/*.
   * save rum output in rum.$SPECIES instead of rum.trim. This would have implications in rumalign, rumstatus, htseq, stats, and post
   * add flag to STATS that will run stats on all samples and output stats to the specified xls file 
   * make journal output optional
   * add argument for setting of journal file
   * make DEBUG an argument
   * allow for setting of ngs.sh parameters via environment variables: debug, journal file, repo resource directory, executable locations, src and analyzed directories.
   * Need to version each module.
   * Integrate annotateGeneCnts.py into HTSEQ
   * Update STATS for STAR and TRIM output
   * remove trailing '/' from sample ID, if present
   * need to output version information for HTSeq