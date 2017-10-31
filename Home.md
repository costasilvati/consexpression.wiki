# Consexpression

There are many options for RNA-Seq data analysis, this tool perform seven tools and return the differential expressed genes indicate at least four tools. On this tutorial, we will use the approach implemented by the consexpression software.

## Installing the consexpression and other packages

The first thing to to is to install the consexpression tool, which will make all the tools available for you. For this, within command line, type the following command:

R

This command will open a R session. Type following command:

source('http://www.bioconductor.org/biocLite.R')

This command will make the Bioconductor installer available for you. The installer is called biocLite, so the command below install the required packages:

pkgs = c('XML', 'limma', 'BiocGenerics', 'Biobase', 'locfit', 'lattice', 'edgeR', 'DESeq', 'pasilla', 'gplots', 'RColorBrewer', 'GenomicRanges', 'blockmodeling', 'testthat')
biocLite(pkgs)
The command above will install all the required dependences that will be needed to setup the infra-structure for the data analysis. This procedure can take a few minutes to complete. Be sure to watch out for error messages. These will need to be handled manually.

