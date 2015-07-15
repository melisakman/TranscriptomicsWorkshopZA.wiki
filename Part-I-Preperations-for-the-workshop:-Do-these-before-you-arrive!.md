ATTN! We will be using Mac/Linux systems during the workshop. If your laptop does not support these systems, you can form groups with others or simply go over the pipeline with me. 

## Learning goals:

1. To learn basic command-line tools
2. Learn about ways you can integrate RNA-seq in your research
3. To have a sense of the tools that are used in RNA-seq analysis
4. To see that it is not hard to do.

It would be good if you could have a look at this preparation material before you come to the workshop. There are also some things you should download and we might have limited internet connection during the workshop so better do it now. So come prepared, other wise you might delay the workshop and we might not be able to get through the most fun part!

## Some terminal basics

We will be using the terminal window quite a lot in this workshop. If you are not familiar with the terminal, it is basically a text based interface. So like Windows but with no windows. If you do not know how to open one go ahead and search for it in your search bar. I will spend 10 minutes on how to use some basic but very useful comments such as:

`mor~$ ls
Applications	Documents	Google Drive	Movies		Public		bootcamp
DataAnalysis	Downloads	Library		Music		VirtualBox VMs	igv
Desktop		Dropbox		MapManData	Pictures	blast2go	times.csv
mor~$ mkdir RNAseq
mor~$ ls
Applications	Documents	Google Drive	Movies		Public		blast2go	times.csv
DataAnalysis	Downloads	Library		Music		RNAseq		bootcamp
Desktop		Dropbox		MapManData	Pictures	VirtualBox VMs	igv
mor~$ cd RNAseq/
mor~/RNAseq$ ls
mor~/RNAseq$ `

`ls` # list 

`mkdir` # make a new directory

`cd` # change directory

`cp` # copy

`rm` # remove

`mv` # move

`grep` # search strings in a file

`cat` # concatenate


Now you are more familiar with the terminal, let's set up your git rep. This is our basic way of sharing data and scripts for the workshop.

## How to set up your git
- Open a terminal window
- Go to the folder where you want to have your Project material with:
`cd ~/foldername`

- clone the github repository to your local computer with:

`git clone https://github.com/melisakman/TranscriptomicsWorkshopZA.git`

Now you should have this folder with the data and some manuals and scripts.