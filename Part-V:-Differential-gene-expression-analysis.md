# We have the count data, now what?
You can do many many things with this data set. It is like a community trait data (you know what I mean if you are an ecologist) with quite a lot of unknowns but also much more to discover. Let's dig in!

## First things first (see edgeR_script.R)

- Open R and load packages edgeR and limma (hopefully you have installed these before you came)
- Load your data
- Create DGEList object
- Normalize your libraries
- Estimate common/Tagwise dispersions

## Now we can have a general look at our dataset (Multi Dimensional Scaling-MDS plots)
- Just plot with plotMDS function and play around with some options (how many genes to look at, what kind of gene sets to use etc.)
- Can the MDS-axes be explained by environmental variables of the source populations? Let's have a look at the trait and environmental variables dataset.
- Does it look promising? Can we continue?

## Are there differentially expressed genes between populations?

Let's first do an ANOVA-like analysis to detect genes that show variation between populations. And then, have a look at simple regressions between environmental variables and traits gene by gene. This is not a very optimal way to do this type of analysis and there are better ways to reveal pathways/genes that correlate with the source population environment and/or sibling traits. We will look at it tomorrow.
 
