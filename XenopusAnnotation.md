# Making a GTF file for UCSC genome
XenBase annotation is primarily maintained as GFF3 via GitLab (derived from NCBI annotation). 
* _X. laevis_: https://gitlab.com/Xenbase/genomics/XENLA_9.2
* _X. tropicalis_: https://gitlab.com/Xenbase/genomics/XENTR_9.1

But this file is not compatible with some tools requiring a GTF file (i.e. STAR aligner). Also, there are some records which I do not want to use (i.e. many misc_RNAs), so I made a set of scripts to convert it to GTF. 

## utils/split-gff3-by-seqname.py
First, for convenience, I split the GFF3 file for each chromosome. Because there are many scaffolds, I use a single file for all scaffolds. A GFF3 file distributed by Xenbase above is used as an input. 

## utils/rename-scaffold.py
Xenbase GFF3 file use 'ScaffoldXXX' for a scaffold not assigned to the chromosome, and use 'MT' for mtDNA. But [UCSC xenLae2](http://hgdownload.cse.ucsc.edu/goldenPath/xenLae2/) uses NCBI RefSeq accession ID for a non-chromosomal scaffold, and use 'chrM' for mtDNA. So I convert all those names to be compatible with xenLae2 sequences. 
(I did not consider NCBI version, because it uses NCBI RefSeq accession ID even for the chromosome.)

The result files are available at http://genome.taejoonlab.org/pub/xenopus/annotation/Xenbase/gff3_by_seqname/
(Files ending with '.orig' are files for mtDNA and scaffolds before changing the names.)

## ncbi_gff3-to-gtf.py
Renamed GFF3 files above are converted to GTF files. I only consider the following features: 'gene', 'mRNA', 'tRNA', 'rRNA', 'lnc_RNA', 'exon', 'CDS'. So some records you may be interested in could be dropped. (IMHO, this format is not well organized; I expect that all CDS/exon records have any type of RNA as a parent, but some cases they have a gene as a parent, without any RNA molecule in between.)

The result files are available at http://genome.taejoonlab.org/pub/xenopus/annotation/Xenbase/gtf_by_seqname/
(you can check 'ERROR.log' file if you want to see the dropped records.)

Concatenated chromosome level GFF3/GTF files are also available at http://genome.taejoonlab.org/pub/xenopus/annotation/Xenbase/ 

## annot_scaffolds
Although there are over 100k scaffolds are available, most of them do not contain any feature in the annotation. So I also create 'annot_scaffold' file, which composes of 1,864 sequences with annotation feature. The file is available at http://genome.taejoonlab.org/pub/xenopus/genome/ucsc.xenLae2/