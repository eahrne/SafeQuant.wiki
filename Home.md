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

Below follows a brief guide on how to perform a peptide level analysis of differentially expressed proteins. A couple of Test datasets are available in the ./SafeQuant/PeptidesSQAnalysis_( or ProteinsSQAnalysis)_/tesData/ folder.

1) Complete an Progenesis LC-MS analysis workflow. Generate spreadsheet (.csv) of Progenesis results. File -> Export Feature Data .. -> (keep default check-box selection (Imoprtant!)  

2) Open shell and navigate to the SafeQuant installation folder.

**erikahrne$ cd /Users/user/mytools/SafeQuant/**   

3) Display options

**./PeptidesSQAnalysis/peptideAnalysis.R -h**


usage:  usage: SafeQuant 1.0.1 [options]

options:
	-v, --verbose
		Print extra output [default FALSE]

	-i INPUTFILE, --inputFile=INPUTFILE
		Progenesis csv input file (REQUIRED)

	-o OUTPUTDIR, --outputDir=OUTPUTDIR
		Results Output Directory [default ./]

	-l RESULTSFILELABEL, --resultsFileLabel=RESULTSFILELABEL
		 .pdf & .csv file labels (prefix) [default analysisResults]

	-a PROTEIN ACCESSION REGEXPR, --proteinAccesionFilter=PROTEIN ACCESSION REGEXPR
		Filter features by Accession [default .] (all features kept)

	-p NUMBER OF PEPTIDES, --peptidesForQuantCutoff=NUMBER OF PEPTIDES
		Only include those proteins with have 
						at least x identified peptides [default 1]

	-c SELECTED CONTROL CONDITION, --controlCondition=SELECTED CONTROL CONDITION
		Specifiy condition number to be used as control [default 1]

	-f PROTEIN LEVEL FDR CUTOFF, --fdrCutoff=PROTEIN LEVEL FDR CUTOFF
		Calculating intetnsity ratios for proteins with 
						a identification score corresponding to a fdr cut-off < specified value. [0-1]
						[default 0.01]

	-r INTENSITY RATIO CUTOFF, --ratioCutoff=INTENSITY RATIO CUTOFF
		Intensity ratio (fold change) cut-off used for
						graphics export. >1 [default 1.5]

	-q DIFFERENTIAL EXPRESSION FDR CUT-OFF, --deFdrCutoff=DIFFERENTIAL EXPRESSION FDR CUT-OFF
		fdr cut-off used for graphics. 
						High-lighting features with a qval < specified value. [0-1] [default 0.01]

	-n NAREPLACE, --naReplace=NAREPLACE
		Intensity replacing missing values. [default 100]

	-x PROTEIN SPECIFIC INTENSITY NORMALIZATION, --proteinAccessionNormalization=PROTEIN SPECIFIC INTENSITY NORMALIZATION
		Normalize Intensities by selected protein(s)[default .] (use all proteins).
						!!! Note that the specified proteins will be excluded from results output !!!

	-s, --saveRObject
		Save R objects in 'label'.RData file [default FALSE]

	-z SELECTEDGRAPHICS, --selectedGraphics=SELECTEDGRAPHICS
		Excluded Graphics: give letter for each plot to exclude ex: -z iv 
						(creates all plots but intensity density plots & volcano plot)
						experimental design (e)
						protein score distrib related plots (f)
						intensity density plots (i)
						volcano plots (v)
						sample and condition intensity correlation plots (c)
						hierarchical clustering plots (h)
						differential expression fdr plot (d)	
						[default (all plots) ]

	-t MODIFICATION NAME REGEXPR, --modificationTypeFilter=MODIFICATION NAME REGEXPR
		Filter features by Modification Type [default .] (all features kept)

	-m PRECURSORMASSFILTER, --precursorMassFilter=PRECURSORMASSFILTER
		Precursor mass filter 
						min 1 ppm [default 10 ppm]

	-b TOP X PEPTIDES PER PROTEIN, --topX=TOP X PEPTIDES PER PROTEIN
		creates csv output including the top X 
						most intense features per protein [default 0 = off]

	-d PROTEASETARGET, --proteaseTarget=PROTEASETARGET
		 protease target aa's [default (Trypsin) KR]

	-y, --test
		TEST (parse only first 1000 entries)  [default FALSE]

	-h, --help
		Show this help message and exit
 

4) Execute analysis with default options

erikahrne$ ./PeptidesSQAnalysis/peptideAnalysis.R -i PeptidesSQAnalysis/testData/peptides1.csv -o PeptidesSQAnalysis/out/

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