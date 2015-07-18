## Creating a reference de-novo transcriptome assembly

I use Trinity for the de-novo assembly and CAP3 to reduce the redundancies in assemblies created. 

http://trinityrnaseq.github.io/#installation
http://seq.cs.iastate.edu/

We are not doing these in the workshop since this is computationally demanding. This program requires a linux server to run ans uses a lot of memory. But with smaller datasets you can run it on your laptop. If you want to try it out later here are the scripts I use.

First I do a digital normalization since the amount of reads are usually too much for trinity to handle and also there are so many redundant reads in a transcriptome sequencing study. 

`normalize_by_kmer_coverage.pl --seqType fq --left forward_trimmed.fastq --right reverse_trimmed.fq --pairs_together --PARALLEL_STATS --JM 300G --max_cov 50 --JELLY_CPU 16 --output normalizated`

After normalization the data is ready to be used in de-novo assembly. Now it will have an extension as ".normalized". You can run the assembler with this script:

`Trinity.pl --seqType fq --left forward_trimmed.normalized.fq --right reverse_trimmed_normalized.fa --JM 300G --CPU 16 --output assembly`

This will create quite a lot of files but the one you need is called Trinity.fasta. This is your de-novo assembly.

No de-novo assembler is perfect (yet!), so theer will be a alot of error and redundancies in your assembly. In order to test which genes (or usually called as contigs) are really represented by mapping your reads back to the assembly and filtering those that do not have any alignments. This next step is called an abundance estimation and the program later will filter out the contigs that do not meet our criteria of re-mapping:

`align_and_estimate_abundance.pl --transcripts assembly/Trinity.fasta --seqType fq --left forward_trimmed.fq --right reverse_trimmed.fq --est_method RSEM --aln_method bowtie2 --debug --output_dir RSEM --trinity_mode --prep_reference`

Now you can use CAP3 to re-assemble your transcriptome to get rid of redundancies and make your contigs longer. I will not go into detail here.

Now your assembly is ready to be annotated. I do this with BLAST. Again, we are not going to do this in this workshop but here are the scripts in case you would like to do this. We will first select an organisms that is nicely annotated to use as a reference to map our contigs to. Arabidopsis works for most plants, it worked for my Proteas. By using the genome or the reference transcriptome of this species we will construct a database.

`makeblastdb -in yourAnnotatedOrganism.fasta -input_type fasta -dbtype nucl -title reference -out reference`

`blastn -query Trinity_RSEM_CAP3.fasta -db reference -word_size 11 -gapopen 5 -gapextend 2 -reward 2 -penalty -3 -template_type coding -template_length 18 -window_size 40 -outfmt "7 qseqid qlen sseqid slen evalue bitscore score length pident nident mismatch positive gapopen gaps" -out annotation.csv

## Mapping the reads to a reference

Now we are going to map our reads to this annotated reference by using BWA-mem. First we need to create an index that is going to be used by BWA (http://bio-bwa.sourceforge.net/bwa.shtml) as the reference.

`bwa index -p yourindex -a is Trinity_RSEM_CAP3.fasta`

And then map our reads to this index.

`bwa mem -t 16 -a yourindex demultiplexed_sample1.fastq > demultiplexed_sample1.sam`

Repeat this for all your samples.

## Sorting sam files and removing secondary alignments 

Now we have created SAM files for all of our multiplexed samples and will be converting them to BAM files with these amazing set of tools (http://samtools.sourceforge.net/samtools.shtml). We will also remove any alignments which are not primary to avoid secondary, tertiary counts for these reads.

`samtools view -bS -F 0x0100 demultiplexed_sample1.sam | samtools sort -m 30000000000 - demultiplexed_sample1_sorted`

There is no consensus over this but some people like to remove duplicate reads before they start differential gene expression. I do not do this since it is hard to decide what is duplicated or not with a de-novo assembly. Now let's convert them back to SAM format

`samtools view -h demultiplexed_sample1_sorted.bam > demultiplexed_sample1_sorted.sam`

At this step you now have several copies of your data in different formats or structures. You might want to delete some of these files if you are clogging your hard disk or your space on a cluster. I would keep the original fastq.gz files together with these sorted SAM files.

And now you can use one of the available expression counter such as countxpresison.py on this website.
http://sfg.stanford.edu/scripts.html

This will give you your count data to do further DE analysis.

