## How does a sequence dataset look like?
Raw sequence fastq files from the sequencing facility:

`@DJB77P1:454:H0FA5ADXX:2:1101:1969:2190 1:N:0:
AGGGAGAAAATAGATAGACGAACACAGATTGAACCTTAAATGTCTGCAAGAAAGATTACAATCAAGCTATTTTGTCCTGCTTTGT
+
HHHJJIIHHGGGIJJJJJIJIJJJJJJJJJJIIJJJJJGJJJIJJJGJIJIHGHHHFFFFFFCEEDEEDDDEEDDDDDDDCDDDD`

## What to do after you get your gigs of data

- Quality trimming removes bad reads
- Demultiplexing parses the reads to the x number of individuals and from 1 fastq file, and you end up with x number of new files corresponding to your individuals
- Do not forget to trim your adapter sequences (integrated in trimmomatic)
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

After you map your reads to your reference, you count how many reads give hit to each contig and construct a matrix of count data with your individual names as columns and contig names as rows. 


# OK let's roll!

## Sample download and merging small files

Genome centers usually deliver your sequences via ftp. Follow the instructions you were given. 

`mget *.fastq`

These might be in 1 file or multiple to enable faster download process. In order to concatenated these files, I use "cat" comment. One easy way without writing a for loop function is to use "ls" within the folder where you have your samples and than copy that to a text file, put cat at the beginning and finish with "> combined.fastq.gz". Pretty standard.

`cat File1.fastq.gz File2.fastq.gz File3.fastq.gz ... > combined.fastq.gz`

## Quality control

I use fastqc for quality control. See http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

For Mac simply download the dmg file and open the app. It is pretty intuitive to use. It shoudl also have a graphical interface for Linux and Windows.

In case you would like to run it from command line:

`fastqc forward.fastq reverse.fastq`

This will produce a few stats for you to look at. 

Since this is your raw data it might not look perfect, you will have some weird things going on especially at the start (up to 10 bp) which possibly arises from the random hexamers you are using for cDNA synthesis. Never mind these. They do not cause a problem in the downstream analyses.

## Quality trimming

The sequencing files usually come in zipped format with the ".gz" extension. In our case the file is already unzipped since we are only using a small dataset. In case they are zipped, you unzip them like this:

`gzip forward.fastq.gz`

You need an adapter file. Sometimes there is adapter contamination in your samples, trimmomatic trims them also. This is basically a fasta file with your 2 adapter sequences. Looks like this:

adapters.fa:

`>adapter1
ATCGATCGATCGATCGATCGAT
>adapter 2
TCGATGCATGACTAGATCATAT`

Ok now let's trimm!

`java -jar Trimmomatic-0.33/trimmomatic-0.33.jar SE forward.fastq forward_trimmed.fastq ILLUMINACLIP:adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

This takes a couple of minutes on a not-so-good laptop. If you do "ls" in your folder, you will see that there is a new file called forward_trimmed.fastq. This is your new trimmed sequence data. We can now check the quality for both the trimmed and the raw data side by side and look at the differences. You can basically add the new trimmed file on the fastqc app. You will notice slight differences such as reduced number of reads since some are trimmed from the dataset and also size distribution is changed, since bad bases are trimmed from start and end of the reads. Let's go to fastqc website for some really bad sequencing run here:

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

## Demultiplexing

In case you multiplexed your libraries (and I bet you did, if not you should), fastx toolkit has a perl script to demultiplex them. See http://hannonlab.cshl.edu/fastx_toolkit/commandline.html#fastx_barcode_splitter_usage
Please read the instructions and create your barcode sequences. It might come handy to include some keywords in your naming for barcodes such as treatments, populations, sampling day etc. Do not forget to add the specific sample codes. This file is called "adapters.fa" in the RNA-seq folder. It has the sample names on 1 column and the barcode sequences on the other. We are using a program from the fastx tool kit. This tool kit have some really handy things for modifying fastq files. Have a look at the website:

http://hannonlab.cshl.edu/fastx_toolkit/

The code for running the demultiplexer is something like this:

`cat forward_trimmed.fastq | fastxToolkit/fastx_barcode_splitter.pl --bcfile barcodes.txt --bol --prefix forward_ --suffix .fastq --mismatches 1`

Here you can change a few things such as --bol, --prefix, --mismatches. For more info on options, read the manual.

This will create several files with your barcode names and an additional unmatched file where the program could not find any barcode sequences. When the codes finishes running it will print the number of mapped reads for each barcode. Examine this to see if your samples were evenly sequenced.

This takes something like 5-10 minutes. Time for a quick break if you need one!

You can copy and paste these on excell and have a look at the percentage of your reads per sample and decide which ones you want to keep for further analyses. There is really no consensus in this.