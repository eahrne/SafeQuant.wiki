Welcome to the SafeQuant wiki!

## Introduction

Statistical Validation of differentially expressed proteins/peptides, 

SafeQuant allows for statistical validation of differentially expressed (DE) proteins/peptides across two or more sample conditions.
The analysis requires LC-MS runs from biological triplicate samples, per condition, aligned using Progenesis LC-MS
(NonLinear Dynamics). 

## Getting started
[Download](https://github.com/eahrne/SafeQuant/downloads) the latest version of SafeQuant.

Install required R libraries
* limma
* affy
* gplots
* optparse

## Using the tool

SafeQuant is executed from the command line and consists of two separate modules designed to post-process (1) peptide level Progenesis exports (peptideAnalysis.R)  and (2) protein level Progenesis exports. Both tools have very similar functionality, where the the peptide level analysis include some additional features with respect to the protein level analysis.

Below follows a brief overview of how to perform a peptide level analysis of differentially expressed proteins. A couple of Test datasets are available in the ./SafeQuant/PeptidesSQAnalysis_( or ProteinsSQAnalysis)_/tesData/ folder.

1) Complete an Progenesis LC-MS analysis workflow. Generate spreadsheet (.csv) of Progenesis results. File -> EXport Feature Data .. -> (keep default check-box selection (Imoprtant!)  

2) Open shell and navigate to 
****   


 

## Output files

### Spread sheet (.csv)

###  **Graphics**

![experimental design plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/expDesign.jpg)

![identification score related plots](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/scoreDistrib.jpg)

![mass error vs. score  plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/massDiff.jpg)

![intensity distribution related plots](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/rawIntDistrib.jpg)

![intensity correlation](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/pairs.jpg)

![CV bar plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/cvs.jpg)

![volcano plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/volcano.jpg)

![hierarchical clustering plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/cluster.jpg)

![DE vs. FDR plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/deFDR.jpg)

###  **.RData file**
Import data structures created by SafeQuant into R.

R> load("C:/Users/data/SafeQuant_Analysis.RData") 

Contains the following objects:
* GROUPEDNORMINTDATA
* MEDIANNORMINTDATA
* RATIOSMEDIANNORMINTPERCOND
* QVALUESPERCOND
* CVSPERCOND		
* CONTROLCONDITION
* EXPDESIGN 