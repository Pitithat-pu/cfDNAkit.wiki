## Welcome to cfdnakit Wiki
This wiki page provides step-by-step the usage of cfdnakit package to analyse a cfDNA sample.

### Installation
Package was tested on R environment 4.0.0. Now only possible way to install this package is via this github repository.

1. Install prerequisites packages

```
if(! "devtools" %in% rownames(installed.packages()))
    install.packages("devtools")  ### install devtools
if(! "BiocManager" %in% rownames(installed.packages()))
    install.packages("BiocManager")   ### install BiocManager
```
2. Install cfdnakit package
```
library(devtools)  ### use devtools
install_github("Pitithat-pu/cfdnakit") ### install cfDNAKit 
```
3. The installation should work fine without non-zero exit status. Try load cfdnakit package into current R session
```
library(cfdnakit) ### Load cfdnakit package
```
