## Creating a reference de-novo transcriptome assembly

I use Trinity for the de-novo assembly and CAP3 to reduce the redundencies in assemblies created. We are not doing these in the workshop since this is computationally demendaing. But in case you would like to do it, here are the scripts I used.

First I do a digital normalization since the amount of reads are usually too much for trinity to handle and also there are so many redundant reads in a transcriptome sequencing study. 

`normalize_by_kmer_coverage.pl --seqType fa --left forward.fasta --right reverse.fasta --pairs_together --PARALLEL_STATS --JM 300G --max_cov 50 --JELLY_CPU 16 --output normalizated`

After normalization the data is ready to be used in de-novo assembly with this script:

`Trinity.pl --seqType fa --left forward.normalized.fa --right reverse_normalized.fa --JM 300G --CPU 16 --output assembly1`

The next step here is to do an abundance estimation and filter out the contigs that do not meet our criteria of re-mapping:

`align_and_estimate_abundance.pl --transcripts assembly1/Trinity.fasta --seqType fa --left forward.fasta --right reverse.fasta --est_method RSEM --aln_method bowtie2 --debug --output_dir RSEM --trinity_mode --prep_reference`

Now your assembly is ready to be annotated. I do this with BLAST. Again, we are not going to do this in this workshop but here are the scripts in case you would like to do this. We will first select an organisms that is nicely annotated to use as a reference to map our contigs to. Then by using the genome or the reference transcriptome of this species we will construct a database.

`makeblastdb -in yourAnnotatedOrganism.fasta -input_type fasta -dbtype nucl -title reference -out reference`

`blastn -query Trinity.fasta -db reference -word_size 11 -gapopen 5 -gapextend 2 -reward 2 -penalty -3 -template_type coding -template_length 18 -window_size 40 -outfmt "7 qseqid qlen sseqid slen evalue bitscore score length pident nident mismatch positive gapopen gaps" -out annotation.csv

## Mapping the reads to a reference

Now we are going to map our reads to this annotated reference by using BWA-mem. First we need to create an index that is going to be used by BWA (http://bio-bwa.sourceforge.net/bwa.shtml) as the reference.

`bwa index -p yourindex -a is reference.fasta`

And then map our reads to this index.

`bwa mem -t 16 -a yourindex demultiplexed_sample1.fastq > demultiplexed_sample1.sam`

Repeat this for all your samples.

## Sorting sam files and removing secondary alignments 

Now we have created SAM files for all of our multiplexed samples and will be converting them to BAM files with these amazing set of tools (http://samtools.sourceforge.net/samtools.shtml). We will also remove any alignments which are not primary to avoid secondary, tertiary counts for these reads.

`samtools view -bS -F 0x0100 demultiplexed_sample1.sam | samtools sort -m 30000000000 - demultiplexed_sample1_sorted`

There is no consensus over this but ome people like to remove duplicate reads before they start differential gene expression. I do not do this since it is hard to decide what is duplicated or not with a de-novo assembly. Now let's convert them back to SAM format

`samtools view -h demultiplexed_sample1_sorted.bam > demultiplexed_sample1_sorted.sam`

At this step you now have several copies of your data in different formats or structures. You might want to delete some of these files if you are clogging your harddisk or your space on a cluster. I would keep the original fastq.gz files together with these sorted SAM files.

And now you can use one of the available expression counter such as countxpresison.py on this website.
http://sfg.stanford.edu/scripts.html

This will give you your count data to do further DE analysis.

