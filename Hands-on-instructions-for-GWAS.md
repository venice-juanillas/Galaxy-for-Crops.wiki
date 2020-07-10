# GWAS hands-on

## 1. Data import

#### Genotype data
The test genotype data is already in Galaxy data libraries. You can get it as follows: 

Navigate to **Data Libraries -> Test Dataset -> GEMMA** .
Select 3 files starting "data500-pruned" (extensions bed, bim, and fam). 
After selecting, click on "Export to History - > as Datasets". 
Click on "Analyze Data" to get back to main Galaxy view.

#### Phenotype data 
Upload the test phenotype data from your machine. (We will share the test phenotype data by email or using this repository (link))

## 2. Data preparation

a. Subsetting and filtering  ( TODO )

    * Tool: Filter by PLINK

b. Linkage disequilibrium (LD) pruning  (TODO)

    * Tool: LD pruning (PLINK)

## 3. Pre-GWAS analyses

a. **Assessment of population structure using Principal Components Analysis (PCA)**. 

    * Tool: Compute PCA

After computing PCA, we need to *convert PCA output to tabular* using **Text Manipulation -> Convert delimiters to TAB**.      

(*Note*: for this to work, PCA output should be recognized as text. 

    * Tool: Visualize data -> Scatterplot. Choose PC1 and PC2, then PC1 and PC3

b. **Prepate PCA output for use with GEMMA**. Decide on number N of principal components to use and cut N+1 columns from the file (pca_for_gemma.txt)


c. You may want to **check association between phenotype and population structure** to anticipate how badly the p-values would be inflated if you don't correct for population structure.   For this tutorial, we will assess the association visually, using a scatterplot of the phenotype against  PC1 or PC2. 

## 4. Running GWAS model

a. Compute kinship (relatedness) matrix

    Tool: Compute Kinship matrix

b. Run MLM . 

    Tool: Association using Linear Mixed Model

## 5. Evaluation of results

a. Manhattan plot and QQ plot

    Tool:  Plot Results (for both Manhattan and QQ plots)
    
b. Proportion of variance explained, check for convergence issues (See association log file).

    HOWTO : Check the Log file output, look for the line with "pve"

## 6. Zoom in on peaks

a. (LD based SNP clumping)

a. (Regional Manhattan plot)





