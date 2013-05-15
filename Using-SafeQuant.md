Welcome to the SafeQuant wiki!

## Introduction

SafeQuant allows for statistical validation of differentially expressed (DE) proteins/peptides across two or more sample conditions.
The analysis requires LC-MS runs from biological triplicate samples, per condition, aligned using Progenesis LC-MS
(NonLinear Dynamics). 

For each peptide/protein (identified using a database search tool such as Mascot, Sequest or X!Tandem) an expression ratio is calculated based on the median feature intensity of the biological triplicate samples. Each ratio is subjected to statistical validation accounting for the variation of peptide intensities per condition, as well as the total number of detected features (adjustment for multiple testing). In addition to a simple spreadsheet export the SafeQuant analysis output provide numerous graphics to visualize global differences between sample conditions.

## Getting started
[Download](https://github.com/eahrne/SafeQuant/downloads) the latest version of SafeQuant.

Install R, [‘The R Project for Statistical Computing’](http://www.r-project.org/)

Install required R libraries
* limma
* affy
* gplots
* optparse

## Using the tool

SafeQuant is executed from the command line and consists of two separate modules designed to post-process (1) peptide level Progenesis exports (peptideAnalysis.R)  and (2) protein level Progenesis exports. Both tools have very similar functionality, where the the peptide level analysis include some additional features.

Below follows a brief guide on how to perform a peptide level analysis of differentially expressed proteins. A couple of Test datasets are available in the ./SafeQuant/PeptidesSQAnalysis/tesData/ directory.

1) Complete an Progenesis LC-MS analysis workflow. Generate spreadsheet (.csv) of Progenesis results. File -> Export Feature Data .. -> (keep default check-box selection (Imoprtant!)  

(When performing a protein level analysis, File -> Export Protein Measurements .. (Default Selection!) )

2) Open shell and navigate to the SafeQuant installation directory.

	user$ cd /Users/user/mytools/SafeQuant/   

3) Execute analysis with default options

	user$ Rscript ./PeptidesSQAnalysis/peptideAnalysis.R -i PeptidesSQAnalysis/testData/peptides1.csv -o PeptidesSQAnalysis/out/

-i path to input file
-o path to output directory
-l output file label

Note that Windows users may have to provide the full path to Rscript

e.g.

	c:\Program Files\R\R-2.14.0\bin\Rscript ./PeptidesSQAnalysis/peptideAnalysis.R -i PeptidesSQAnalysis/testData/peptides1.csv -o PeptidesSQAnalysis/out/


4) Display options

	user$ Rscript ./PeptidesSQAnalysis/peptideAnalysis.R -h	

	usage:  usage: SafeQuant 1.0.2 [options]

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
		TEST [default FALSE]

	-h, --help
		Show this help message and exit
 

5) Further explanation of some of the user options:

Data filtering
The user has several options for data filtering:

I) Peptide level FDR cutoff.
Provided that the Progenesis .csv export file includes decoy entries, spurious peptide identification can be filtered out based on a peptide level FDR cutoff specified by the user (-f option default 0.01) 

II) Protein Accession filter
The user can choose to focus the DE analysis on peptides belonging to a certain group of Proteins or carrying a defined Post-Translational Modification (e.g. Phosphorylation) (-a and –t options)

III) Precursor Mass Error Filter (peptide analysis specific option)
The user can choose to exclude all peptide identifications with a precursor mass error exceeding a set threshold (-m option, default 10 ppm)

Data normalization
After the initial data filtering steps and replacement of missing intensity values the data is normalized i.e. the total intensity sum of all peptide features is scaled to be equal for all samples.

Missing peptide intensity values can be replaced by a user-defined intensity (-n option default 100).  

Analysis of Differential Expression
Feature intensities are summed per unique peptide sequence. Modified and non-modified variants of the same peptide are treated as separate peptide entries. 

Peptide expression ratios are calculated as the intensity ratios of triplicate medians. Each expression ratio is associated with a *q-value (p-value adjusted for multiple testing)

*a modified t-statistic is calculated using the [empirical Bayes method, Smyth (2004)](http://www.ncbi.nlm.nih.gov/pubmed/16646809), and subsequently adjusted for multiple testing using the [Benjamin & Hochberg (1995)](http://www.jstor.org/stable/2346101) method. 

**TIP !!!**

Processing large peptide level input files can be slow, it may be meaningful to filter out features not annotated with a peptides sequence, prior to SafeQuant analysis. The perl script filterLargeProgenesisPeptideFile.pl ( available in the ./SafeQuant/script/ directory) can be used for this purpose. 

	user$ perl filterLargeProgenesisPeptideFile.pl largeFile.csv


## Output files

###  **Graphics**
The .pdf file contains various graphics visualizing global differences between sample conditions, including:

![experimental design plot](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/expDesign.jpg)

An overview of the experimental design. The user specified control condition is underlined.

![identification score related plots](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/scoreDistrib.jpg)

Peptide/Protein Identification Score related plots. 

![mass error vs. score  plot](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/massDiff.jpg)

Precursor Mass Error (in ppm) vs. target decoy peptide identification score distributions. The blue line indicates the user specified mass error cut-off. 

![intensity distribution related plots](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/rawIntDistrib.jpg)

The log raw intensity distributions per condition/sample (upper plot) and the raw intensity sum per sample (lower plot).

![intensity correlation](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/pairs.jpg)

Peptide intensity correlation log-log plots, per sample and per condition.

![CV bar plot](https://github.com/eahrne/SafeQuant/raw/v1.0.2/wiki/resources/cvs.jpg)

The Coefficient of Variance distributions per condition.

![volcano plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/volcano.jpg)

A Volcano plot displaying the log2 ratio and  -log10 q-value for all compared conditions. The color coding the maximum Coefficient of Variance per peptide/protein. The upper left/right squares indicate differentially expressed peptides/proteins in accordance with the user specified ratio and q-value cut-offs.	

![hierarchical clustering plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/cluster.jpg)

A Hierarchical Clustering Heat map showing the global similarity with respect to measured peptide feature intensities, for of all analyzed samples. Peptide/Protein intensities are normalized by the maximum intensity sample.

![DE vs. FDR plot](https://github.com/eahrne/SafeQuant/raw/v1.0.1/wiki/resources/deFDR.jpg)

The number of up/down regulated peptides/proteins as a function of q-value cut-off.

### Spread sheet (.csv)

The exported .csv file contains all data underlying the plots listed in the .pdf file e.g. median ratios and q-values per peptide/protein and condition comparison. Data columns are tab-delimitated and can be explored using e.g. Microsoft Excel or Open Office Calc.

###  **.RData file**
Import data structures created by SafeQuant into R.

	R> load("C:/User/data/SafeQuant_Analysis.RData") 

Contains the following objects:
* PROTEINS
* GROUPEDRAWINTDATA
* GROUPEDSPECCOUNTDATA
* GROUPEDNORMINTDATA
* MEDIANNORMINTDATA
* RATIOSMEDIANNORMINTPERCOND
* QVALUESPERCOND
* CVSPERCOND		
* CONTROLCONDITION
* EXPDESIGN 


## Publications

* [Large-scale quantitative assessment of different in-solution protein digestion protocols reveals superior cleavage efficiency of tandem Lys-C/trypsin proteolysis over trypsin digestion
Timo Glatter, Christina Ludwig, Erik Ahrne, Ruedi Aebersold, Albert J.R. Heck, and Alexander Schmidt
Journal of Proteome Research Just Accepted Manuscript](http://pubs.acs.org/doi/abs/10.1021/pr300273g)