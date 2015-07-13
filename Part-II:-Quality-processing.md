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



