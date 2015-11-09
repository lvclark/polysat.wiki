# polysat

**Are missing data allowed in polysat?**

Yes! For the Structure, GenoDive, SPAGeDi, and Tetrasat/Tetra formats, you can code the missing data as you normally would for that format. For the GeneMapper format, you can either delete rows with missing data, or fill in a -9 in the first allele column for that row.

**In read.GeneMapper I got the error "line 2 did not have X elements".**

Each line of the file needs to have the same number of tab stops. You can add these manually in a text editor, or if you open and save the file in a spreadsheet program it should automatically insert the right number of tab stops.

**Do all populations need to have the same number of individuals? Do the samples have to be ordered by population?** 

No.  Say you made a tab-delimited text file that looked something like this:

    sample	pop
    samA	1
    samB	2
    samC	1
    samD	1
    samE	3

Where the "sample" column contained the names of your samples exactly as they were in the files with the genotypes (although not necessarily in the same order), and the "pop" column contained the population ID.  Say the file is named "mytable.txt".

    poptable <- read.table("mytable.txt", sep="\t", header=TRUE, row.names=1)
    PopInfo(mydata) <- poptable[Samples(mydata),"pop"]

I like to import tables like this to go with my data, containing geographical or morphological information, colors that I want to use for plotting, etc.

# R base and other packages

**I have made my PCoA plot. Can I add a label for each sample?**

Yes.  See `?text`.

**How can I assign each population its own color or symbol for plotting?**

In the example below, it is assumed that there are ten populations, and that principal coordinates analysis has been done to generate an object called `pca` as in the "Getting Started" portion of the tutorial.

    ## Using colors
    # generate ten colors; there are other ways to do this, or you can make a character vector containing
    # the color names that you want.  (Google "R colors")
    popcolors <- rainbow(10)

    # take a look at the colors generated
    plot(1:10, 1:10, col=popcolors)

    # for a plot containing all individuals
    plot(pca[,1], pca[,2], col=popcolors[PopInfo(mydata)])

    # for a plot containing a subset of individuals, called "subset" here
    pca2 <- cmdscale(testmat[subset,subset])
    plot(pca2[,1], pca2[,2], col=popcolors[PopInfo(mydata)[subset]])

    ## Using symbols
    # Choose the first ten symbols in R; there are others.
    popsym <- 0:9

    # take a look at the symbols
    plot(1:10, 1:10, pch=popsym)

    # use the symbols in your plot
    plot(pca[,1], pca[,2], pch=popsym[PopInfo(mydata)])

    ## Using a combination of colors and symbols
    popsym <- c(0,0,1,1,2,2,5,5,6,6)
    popcol <- rep(c("red","blue"), times=5)
    plot(1:10, 1:10, pch=popsym, col=popcol)
    plot(pca[,1], pca[,2], pch=popsym[PopInfo(mydata)], col=popcol[PopInfo(mydata)])

**How can I find the percentage of variation represented by the axes in Principal Coordinate Analysis?**

When you run `cmdscale`, use `eig=TRUE`. Then (assuming here you name the output `pca`) you can do `pca$eig/sum(pca$eig)`. When you plot the points, you will now have to use `pca$points[,1]` and `pca$points[,2]` instead of `pca[,1]` and `pca[,2]`. See `?cmdscale`.

**I tried to do PCoA (cmdscale) but got the error "NA values not allowed in d."**

If you only have one or two loci, you will need to exclude all individuals with missing data from your analysis. If you have three or more loci and still see this error, you may need to exclude individuals that are missing genotypes at multiple loci. This will prevent missing data (`NA`) in the distance matrix (`d`).

**Can I use my distance matrix to make a neighbor-joining tree instead of a PCoA plot?**

The R package `ape` works well for making neighbor-joining trees, and I have gotten it to work on distance matrices produced by `polysat`.

**Can I generate bootstrap values for the neighbor joining tree produced by ape using a distance matrix from polysat?**

Here is an example using data installed with polysat.

    load("D:\\Program Files\\R-3.2.0\\library\\polysat\\data\\testgenotypes.RData")
    library(polysat)
    library(ape)

    summary(testgenotypes)

    # get a distance matrix for each locus
    mydist <- meandistance.matrix(testgenotypes, all.distances=TRUE)
    # get the tree when each locus is used once
    consensustree <- njs(mydist[[2]])

    # make a list to hold 100 neighbor-joining trees
    mytrees <- list()
    length(mytrees) <- 100

    # bootstrap the mean distance matrix 100 times and make an NJ tree each time
    for(i in 1:100){
      # bootstrap the index of loci to use (sample with replacement)
      theseloci <- sample(length(Loci(testgenotypes)), replace=TRUE)
      # recalculate genetic distances
      thesedist <- meandist.from.array(mydist[[1]][theseloci,,])
      # calculate tree
      mytrees[[i]] <- njs(thesedist)
    }

    # get bootstrap values from the list of trees
    myboot <- prop.clades(consensustree, part = prop.part(mytrees, check.labels=FALSE))

    # print the bootstrap values onto the tree
    plot(consensustree)
    nodelabels(text=myboot)