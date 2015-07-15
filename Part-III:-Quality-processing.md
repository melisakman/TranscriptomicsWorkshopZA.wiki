# Construct your tentative analysis pipeline: Things to think about
- Sequencing platforms and details (length of reads, depth of sequencing, multiplexing options etc.)
- Pre-processing your raw sequencing files (quality issues, demultiplexing, adapter trimming etc.)
- Do you have a reference to map your reads?
- How can you detect differentially expressed genes between populations coming from different environments?
- How do you annotate your genes in case you are working with non-model organisms?
- How do you make sense of a potentially huge list of genes that are differentially expressed between populations?
- How do you relate these patterns to your environmental and trait variables? 
- How do you confirm that the genes or gene groups you identify as important are indeed important in terms of evolutionary processes?

---------------------------------------------------------------------------------------
##  Sequencing platforms
- Illumina
- PacBio
- 454 Roche 

## How does a transcriptomics dataset look like?
Raw sequence fastq files from the sequencing facility:

`@DJB77P1:454:H0FA5ADXX:2:1101:1969:2190 1:N:0:
AGGGAGAAAATAGATAGACGAACACAGATTGAACCTTAAATGTCTGCAAGAAAGATTACAATCAAGCTATTTTGTCCTGCTTTGT

+

HHHJJIIHHGGGIJJJJJIJIJJJJJJJJJJIIJJJJJGJJJIJJJGJIJIHGHHHFFFFFFCEEDEEDDDEEDDDDDDDCDDDD`

## What to do after you get your gigs of data

- Quality trimming removes bad reads
- Demultiplexing parses the reads to the x number of individuals and from 1 fastq file, and you end up with x number of new files corresponding to your individuals
- Do not forget to trim your adapter sequences
- You map your reads to a reference. You do not have a reference? Do not worry, there is a solution to that and working with non-model organisms is awesome!

## How to construct a reference transcriptome
- Sequence many tissues
- Sequence many developmental stages
- Sequence a few times in a day
- Sequence deeply
- Do de-novo assembly (Trinity, SOAPdenovo, ABYSS etc.)
- Filter bad contigs 
- Annotate and 
- Voila!, you are good to go.

## But, how do we annotate our genes?
- Use BLAST to map your genes to the closest model organism's extensive genome or transcriptome libraries
- You do not have that? Then BLAST them to several other species and construct an orthologous group cluster with orthoMCL (this program is great to validate your genes and see how many orthologous genes you have in your reference transcriptome)
- Use BLAST2GO, a typical way of blasting to all the databases to see how many hits you have to all the other species. It is easy to use and has an interface if you need one.
- You can also do a quick GO (gene ontology) analysis if you are curious about the pathways or functional categories that are represented the most in your reference transcriptome. Check [this](http://cbl-gorilla.cs.technion.ac.il/) out, very easy to use!

## Finally your beautiful count data 

After you map your reads to your reference, you count how many reads give hit to each contig and construct a matrix of count data with your individual names as columns and contig names as rows. Take a look at the countData.csv file.


# OK let's roll!

## Sample download and merging small files

Genome centers usually deliver your sequences via ftp. Follow the instructions you were given. 

`mget *.fastq`

These might be in 1 file or multiple to enable faster download process. In order to concatenated these files, I use "cat" comment. One easy way without writing a for loop function is to use "ls" within the folder where you have your samples and than copy that to a text file, put cat at the beginning and finish with "> combined.fastq.gz". Pretty standard.

`cat File1.fastq.gz File2.fastq.gz File3.fastq.gz ... > combined.fastq.gz`

## Quality control

I use fastqc for quality control. See http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

`fastqc combined.fastq.gz`

This will produce a few files for you to look at. If you are running your scripts on a cluster, you might need to download them to your local computer. You can do this with scp:

`scp username@clustername/folder/combined_fastqc yourLocalFolder`

Simply unzip the folder and open the html document with your favorite browser. Since this is your raw data it might not look perfect, you will have some weird things going on especially at the start (up to 10 bp) which possibly arises from the random hexamers you are using for cDNA synthesis. Never mind these, we will trim them later.

## Quality trimming

I use trimmomatic to trim adapter sequences and low quality reads. Let's first unzip the files. 

`gzip combined.fastq.gz`

and create the adapter file. This is basically a fasta file with your 2 adapter sequences. Looks like this:
adapters.fa:

`>adapter1
ATCGATCGATCGATCGATCGAT
>adapter 2
TCGATGCATGACTAGATCATAT`

Ok now let's trimm!

`java -jar trimmomatic-0.33.jar SE yourFolder/combined.fastq combined_trimmed.fastq ILLUMINACLIP:adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

## Demultiplexing

In case you multiplexed your libraries (and I bet you did), fastx toolkit has a perl script to demultiplex them. See http://hannonlab.cshl.edu/fastx_toolkit/commandline.html#fastx_barcode_splitter_usage
Please read the instructions and create your barcode sequences. It might come handy to include some keywords in your naming for barcodes such as treatments, populations, sampling day etc. Do not forget to add the specific sample codes. It looks something like this:

`cat combined_trimmed.fastq | fastx_barcode_splitter.pl --bcfile barcodes.txt --bol --prefix Exp1 --suffix .fastq --mismatches 1`

Here you can change a few things such as --bol, --prefix, --mismatches. For more info on options, read the manual.

This will create several files with your barcode names and an additional unmatched file where the program could not find any barcode sequences. When the codes finishes running it will print the number of mapped reads for each barcode. Examine this to see if your samples were evenly sequenced.

## Mapping the reads to a reference

I assume that you already have a reference genome or transcriptome, or you have created one de-novo already. Now we are going to map our reads to this reference by using BWA-mem. First we need to create an index that is going to be used by BWA (http://bio-bwa.sourceforge.net/bwa.shtml).

`bwa index -p yourindex -a is yourreference.fasta`

`bwa mem -t 16 -a yourindex /home/makman/ProExp/Demultiplexed/ALMA4/demultiplexed_sample1.fastq > demultiplexed_sample1.sam`

Repeat this for all your samples.

## Sorting sam files and removing secondary alignments 

Now we have created SAM files for all of our multiplexed samples and will be converting them to BAM files with these amazing set of tools (http://samtools.sourceforge.net/samtools.shtml). We will also remove any alignments which are not primary to avoid secondary, tertiary counts for these reads.

`samtools view -bS -F 0x0100 demultiplexed_sample1.sam | samtools sort -m 30000000000 - demultiplexed_sample1_sorted`

There is no consensus over this but ome people like to remove duplicate reads before they start differential gene expression. I do not do this since it is hard to decide what is duplicated or not with SE data. Now let's convert them back to SAM format

`samtools view -h demultiplexed_sample1_sorted.bam > demultiplexed_sample1_sorted.sam`

At this step you now have several copies of your data in different formats or structures. You might want to delete some of these files if you are clogging your harddisk or your space on a cluster. I would keep the original fastq.gz files together with these sorted SAM files.



