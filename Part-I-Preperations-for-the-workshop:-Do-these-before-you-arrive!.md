ATTN! We will be using Mac systems during the workshop (mostly in R applications), however many of the tools available run on Linux based systems. Although tehya re extremenly similar some programs still work the same in the two systems. For this reason, we will not be performing the CPU/memory demanding steps although we will go over them. This is because we have limited time to use remote connections to Linux based clusters (such as Amazon cloud). If your laptop does not support Linux/MacOS systems, you can form groups with others or simply go over the pipeline with me. 

## Learning goals:

1. To learn basic command-line tools
2. Learn about ways you can integrate RNA-seq in your research
3. To have a sense of the tools that are used in RNA-seq analysis
4. To see that it is not hard to do.

It would be good if you could have a look at this preparation material before you come to the workshop. There are also some things you should download and we might have limited internet connection during the workshop so better do it now. So come prepared, other wise you might delay the workshop and we might not be able to get through the most fun part!

## Some terminal basics

We will be using the terminal window quite a lot in this workshop. If you are not familiar with the terminal, it is basically a text based interface. So like Windows but with no windows. If you do not know how to open one go ahead and search for it in your search bar. I will spend 10 minutes on how to use some basic but very useful comments such as:

`ls` # lists what is in the current directory

`mkdir newdirectory` # make a new directory 

`cd newdirectory` # change to newdirectory

`cd ..` # change to one higher directory

`cd ../..` # change to 2 higher directory

`cp filename` # copy file

`rm filename` # remove file

`mv file ../` # move file to 1 upper directory

`grep "string" file` # search strings in a file

`grep "string" file > newStringFile` # search strings in a file and write them to a new file called newStringFile

`cat` # concatenate


Now you are more familiar with the terminal, let's set up your git rep. This is our basic way of sharing data and scripts for the workshop.

## How to set up your git

What is git? Git is a version control protocol that would be very helpful when you are writing and editing things. This could be codes or word documents, it doesn't really matter. It helps you to document version of files in a very efficient way. We are not going to go over how to use git in this workshop, we will only use it to download files from the workshop webpage and also to follow the things we do via the wiki page.

- Open a terminal window
- Go to the folder where you want to have your Project material with:
`cd ~/foldername`

- clone the github repository to your local computer with:

`git clone https://github.com/melisakman/TranscriptomicsWorkshopZA.git`

and the pipeline we will follow is on this website. You will see the steps on the right side and we will go over all these together.

https://github.com/melisakman/TranscriptomicsWorkshopZA/wiki

Now you should have this folder with the data and some manuals and scripts.

## Downloading the programs to use

1. If you do not have R, please download and make sure that it is running. 
http://www.r-project.org/

Then open R and download edgeR package by:

`source("http://bioconductor.org/biocLite.R")

biocLite("edgeR")`

2. Download the quality control tool fastqc here for either Linux or Mac and then install:

http://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc

3. Download the quality trimming tool here:

http://www.usadellab.org/cms/?page=trimmomatic 




