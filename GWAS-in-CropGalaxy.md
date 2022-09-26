GWAS in CropGalaxy
================

## GWAS workflow overview

We assume the reader has some background about GWAS.

Our CropGalaxy workflow includes the following steps:

  - Data preparation and preliminary analyses
      - LD pruning
      - PCA
      - Kinship (relatedness) matrixs
  - Running GWAS models
      - Mixed Linear Model  
      - General linear model  
  - Evaluate results
      - Manhattan plot
      - Quantile-quantile plot
      - Percentage of variance explaineds
  - Focusing on peaks
      - Peak identification and annotation via LD clumping

# Getting data into CropGalaxy

  - Upload from your computer (e.g. your phenotype data)

  - Use pre-loaded shared data (“Data Libraries”)
    
      - Shared data includes genotype data from 3,000 Rice Genomes
        Project (1M LD pruned GWAS dataset)

  - Other methods
    
      - It is possible to import data from public NGS datasets. We will
        not need this in this toutorial

For this tutorial, we will use a subset of 3,000 rice genomes dataset.

We randomly selected 150 samples, then filtered and slightly LD-pruned
the dataset.

Resulting dataset is 150 samples \* 62, 468 SNPs.

## Get Genotype data from Data libraries

Navigate to **Shared Data -\> Data Libraries** in the top menu

Select *Test Dataset*. Then select
GEMMA

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Data-lib-list.png" width="60%">

<!-- <img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Test-dataset-folder.png" width="70%"> -->

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Test-dataset-folder.png" width="60%">

You will see several files. Select 3 files with base name
`data500-pruned` and extension bed,bim, and fam.

Click on Export to
History

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//select-and-export-datasets.png" width="70%">

Create a new History named “myGWAS”.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//create-new-history.png" width="70%">

If successful, the result will look like this:

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//new-history-myGWAS.png" height="150px">

## Note on using your own genotype data

  - required genotype format: PLINK binary (bed/bim/fam)
  - You can convert a text PLINK dataset (PED/MAP) into binary one using
    another tool in Crop Galaxies: “Convert PED to binary”
  - you can convert many formats into PLINK text dataset using TASSEL
    software. (including most commonly used *HapMap* and **VCF**
    datasets)

# Data preparation & preliminary analyses

These include:

  - LD pruning

  - Joining phenotype and genotype data

  - PCA (Population structure)

  - Kinship matrix

## Standard filtering

In our tutorial we are using the dataset that is already filtered, so we
will skip this step.

If you are using a different dataset, you can use the tool “Filter with
PLINK” in “PLINK tools” section. This tool allows you to filter by minor
allele frequency (MAF) and rate of missing call (“geno” parameter of
PLINK).

Typical values for missing call rate threshold are 0.05 - 0.1, and for
MAF they may range from 0.01 to 0.1 depending on panel size. One
possible choice for MAF filter is 0.01 or 10/N, whichever is bigger,
where N is the number of samples. (This says that minor allele count
should be at least 10). In any case, when evaluating significant results
after running GWAS, it is good to look at MAF of the SNPs - if the MAF
is too small, the significance achieved may be too sensitive to noise
and the result should not be taken with high confidence.

Lastly, filtering and LD-pruning should be done on the subset of data
that was phenotyped. I.e. if your GWAS panel was selected from a larger
genotyped dataset, the first step would be removing samples that were
not phenotyped, and then filtering, LD pruning etc.

## LD pruning

LD stands for [linkage
disequilibrium](https://en.wikipedia.org/wiki/Linkage_disequilibrium).

In short, LD pruning is removing SNPs that are correlated (“in high LD”)
to other SNPs.

Why do we need LD pruning in GWAS? Essentially, to have a better chance
at less biased QQ plot.

As for sensitivity and higher / “thicker” peaks, it is desirable to
still run GWAS on the full filtered (i.e. not LD pruned) dataset

| LD pruned                   | Filtered only                    |
| --------------------------- | -------------------------------- |
| Less SNPs                   | More SNPs                        |
| Faster GWAS                 | Slower GWAS                      |
| Lower peaks (miss top SNPs) | **Higher peaks** (more complete) |
| **More correct QQ plot**    | Biased QQ plot                   |

### Creating an LD pruned dataset in Galaxy

Select **PLINK tools** then **LD prune** Select appropriate datasets

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Select-dataset-LDprune.png" width="60%">

Set parameters to the following:

  - window size 25 (it’s in kilobases),
  - window size 1
  - \(R^2\) threshold: 0.6

Click “Execute”

## Principal Component Analysis (PCA)

Why need PCA:

  - One of tools to correct for population structure  
  - PCA is most useful when you run general linear model. Try using
    Linear model with and without PCA covariates, to see the extent of
    population structure impact on p-values.  
  - But, even in MLM (mixed linear model) PCA often helps a little, and
    inclusion of PCs is routinely done, although the impact of PCA is
    secondary to the correction done by mixed model itself.

In our Galaxy workflow, we can use PCA in GWAS in two ways:

  - assess population structure - visualize PCA and PC vs phenotype

  - include as covariates in MLM GWAS ( create covariates file from PCA
    eigenvector file )

### Compute PCA using PLINK

Find the tool **Compute Principal Components** within **GEMMA** tools
section.

Select the datasets.

Click **Execute**

The history will be updated by 3 files:

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//result-after-PCA.png" height="200px">

We will use only one of those, the “PCA covariate file” for the
subsequent analysis.

## Optional: Visualize the PCA

We will use the **Visualization** menu in the top navbar.

Note: using visualization plugin requires registration in the Galaxy
instance you are using. To register, you only need to provide a username
and email, and Galaxy does not share these data with other websites.

Note also that after a day, the tutorial Galaxy instances will be
destroyed, and if you want to use another instance, you will have to
register there.

Cluck on **Visualization**.

Search for **Scatterplot**, select “nvd3” scatterplot.

For PCA visualization, choose the “Eigen Vectors file” output from PCA.
This is a file that has columns FID IID PC1 PC2 … PC10.

Put appropriate axes labels, select data sources. For the alt text you
can put the first or second column - then you can get sample ID of a dot
when hovering.

## Create a covariates file

We could either use PCA covariates file directly, or, if we decide to
use smaller number of PCs, cut the first N+1 column.

For the sake of this example, let’s use the first 3 PCs only.

The “Cut” tool allows specifying columns as “c1-c4”.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//cut-columns_delim_by_ws.png" width="70%">

  - The output is named “Cut on data \#\#” … which is not very
    informative

  - For convenience, I rename the dataset into “covariate file”. This
    can be done by clicking on “Edit attributes” button near the dataset

## Add phenotype to PLINK dataset

  - Tool: **Add Pheno to FAM file**

Select:

  - the FAM file from genotype dataset (LD pruned.fam)
  - a phenotype dataset

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//add-pheno-to-fam.png" width="65%">

This creates 4 outputs (2 for each trait)

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//pheno-fam-GRLT.png" width="60%">

## Compute Kinship matrix

  - Wrong way

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//kinship-wrong.png" width="50%">

This does not work - GEMMA complains that no sample contains phenotype.

  - The correct way is to use a .fam file that has phenotype
    (e.g. output of “Add Pheno to Fam” tool)

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//kinship-right.png" width="60%">

The tool produces a kinship matrix and a log file.

## Run GWAS

We will first do MLM based GWAS

In **GEMMA tools** select **Mixed Linear Model** and fill the parameters
as below:

  - bed file: LD pruned.bed
  - fam file: output file.fam.GRLT.txt
  - bim file: LD pruned.bim

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//MLM-params.png" width="70%">

**Note**. When running GEMMA, make sure to use the FAM file that
contains phenotype.

In our case this is the file fam.GRLT.txt) created by “Add Pheno To Fam”
tool.

Expected outputs: - log file - results table containing p-values

## Look at GWAS results

  - Associations table (contains p-values). This is the main output that
    contains association p-values and will be used to make Manhattan and
    QQ plots, and subsequent analyses.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//view-LMM-result.png" width="70%">

  - Log file: double check that the model run as expected, look at PVE
    (percentage of variance explained), and other values.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//log-file-LMM.png" width="70%">

## Plot Results

The **Plot Results** tool creates two outputs:

1)  Manhattan plot:
      - see peaks, watch fors anomalities
2)  QQ plot

<!-- end list -->

  - Check P-value inflation
  - this is seen in the lowest part of the plots

Before starting the tool, let us discuss an important quesiton -

## logP threshold to call it a peak

This question is answered by various methods of multiple test correction

The most well know is Bonferroni correction
\(\alpha_{Bonf} = \frac{\alpha}{number \ of \  SNPs}\)

It is too conservative, and it assumes independence of each SNP

In our dataset, \(- log_{10}(\alpha_{Bonf}) = 6.6\).

The standard FDR (False Discovery Rate) is similar to Bonferroni for top
SNPs.

One can improve the threshold (make it more reasonable) by esimating the
**effective number of independent tests**.

### Effective number of independent tests

  - There are quite a few methods already. We use methods introduced in
    Li and Ji 2005, Gao 2009.

The tool to estimate this is not yet in galaxy but we computed this
number in advance for this dataset and the effective number of SNPs is
about twice less than the given (~96k vs ~200k).

In terms of Manhattan plot threshold, both Gao and Li and Ji’s estimates
are around 6.2 <!-- $$ - log_{10}(\alpha_{Gao}) = 6.2 $$ --> instead of
Bonferroni’s 6.6 (or even ~7 for non-LD pruned data).

### Running “Plot Results” tool

Run the tool with the following parameters

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//plot-tool-params.png" width="70%">

### Examination of Results: Manhattan plots

Results for MLM with 3 PCs as
covariates

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM_with_PC1-3-manh-genomewide.png" width="70%">

This is LD pruned dataset (r<sup>2</sup> =0.6). Using the original data,
the peak on chr3 is even higher (\>14).

It is good to compare Manhattan plots from different models.

MLM with covariates
(PC1-3)

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM_with_PC1-3-manh-genomewide.png" width="70%">

MLM without
covariates:

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM-noPC-manh-genomewide.png" width="70%">

As you can see, fror this dataset the difference is very small.

### QQ plot

The other output of “Plot Results” tool is a quantile-quantile plot (QQ
plot).

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM_with_PC1-3-QQplot.png" width="60%">

#### QQ plot and inflation of p-values.

<details>

Note that the expected distribution of p-values is uniform on \[0,1\],
that is to say that if a SNP has no effect on trait, the p-value is
equally likely to be anywhere in the interval \[0,1\].

But in GWAS the QQ plot uses log scales (both expected and observed
values are transformed via -log10 function, as in Manhattan plot).

This implies that the density of points is highest near \(x=0\) and
drops as we go along X axis.

In particular, the expected p-values within the interval form 0.1 to 1 -
and these make up 90% of expected p-values - are between x=0 and x=1 on
the QQ plot.

Thus, the region from 0 to 1 on x axis is where to look for inflation.

</details>

Almost no inflation seen in most (~90%) of p-values.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//qqplot-lowest-part.png" width="40%">

This means the correction based on relatedness works well.

Compare this to linear model (i.e. not MLM, but
GLM).

### QQ plots from basic GLM and MLM

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_basic_linear_model-QQplot.png" width="45%">
<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM_with_PC1-3-QQplot.png" width="45%">

Compare also the Manhattan plots of basic LM and
MLM

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_MLM-noPC-manh-genomewide.png" width="70%">

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//Grain_length,_basic_linear_model-manh-genomewide.png" width="70%">

## Peak identification

How do I find where peak starts and ends?

Why bother? Shouldn’t I look at only top SNP?

  - True or false: the casual SNP in the peak is one with highest
    p-value?

  - Undetected variants

  - Missing calls, overlapping deletions - effect on p-values??

The conclusion is that one needs to look at the whole region of strong
LD with the significant SNPs.

**LD-based clumping** helps select SNPs subsets that satisfy - at least
one SNP per peak passes significance threshold (“*index SNP*”) - the
peak includes all SNPs that satisfy 3 conditions: - in LD with index SNP
(r2 \> 0.5 ), - not far from index SNP, - having their p-values also
above certain threshold

It is a convenient way to delineate a haplotype block based on relevant
SNPs.

### LD based results clumping

In the **PLINK tools** section, choose “LD clumping and annotation” and
set the parameters as follows:

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//ld-clump-annot-params-1.png" width="45%">
<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//ld-clump-annot-params-2.png" width="45%">

There are two main outputs, a “ranges annotation report” and “verbose
clumping report”.

#### Verbose report

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//verbose-clumped.png" width="70%">

#### Ranges Report

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//clumped-ranges.png" width="70%">

Note this shows that the peak on Chr3 seems to consist of 3 independent
(no strong LD), although overlapping, haplotype blocks.

However: the larger peak region contains GS3 (Os03g0407400,GS3 Grain
size 3), but separate subpeaks do not - it is in 16729501..16735109,
between 1st and 3rd peaks.

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//haplo-peakSNPs-chr3.png" width="70%">

## Not included in this workflow

  - Peak SNP annotation with effect (planned)
    
      - For now one can use any tool that can merge GWAS results file
        and effect annotation file. Also, PLINK has this command too:
        
        plink –annotate

  - Peak haplotypes analyses
    
    HaploTool

  - subsequent post-GWAS data integration and analysis

<img alt="img" src="https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GWAS/images//haplo-peakSNPs-no-hets.png" width="70%">

## Questions

Please direct any questions to us before and after the conference via
Discord channels or by email (d.chebotarov at IRRI.org), (v.juanillas at
IRRI.org), (ken at IRRI.org)
