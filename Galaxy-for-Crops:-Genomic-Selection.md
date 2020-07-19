# Introduction

## What is Genomic Selection?

**Genomic selection (GS) is a breeding technique used to select traits using genome-wide markers to get an estimate of the breeding values of individuals/breeding lines, known as genomic estimated breeding values (GEBVs). Breeders use GEBVs to select which parents among its breeding population make the best parents to make crosses to produce the trait of interest.**

Spindel J, Begum H, Akdemir D, Virk P, Collard B, et al. (2015) Genomic Selection and Association Mapping in Rice (Oryza sativa): Effect of Trait Genetic Architecture, Training Population Composition, Marker Number and Statistical Model on Accuracy of Rice Genomic Selection in Elite, Tropical Rice Breeding Lines. PLOS Genetics 11(2): e1004982. https://doi.org/10.1371/journal.pgen.1004982

Huang, M., Balimponya, E.G., Mgonja, E.M. et al. Use of genomic selection in breeding rice (Oryza sativa L.) for resistance to rice blast (Magnaporthe oryzae). Mol Breeding 39, 114 (2019). https://doi.org/10.1007/s11032-019-1023-2

## What tools will we cover?
1. BLUE/BLUP Calculator
2. GEBV Calculator
3. Cross Validation

# Important for this session:

* Register to create an account in CropGalaxy.
* Create a new history for each session.
* All datasets that will be used are in **Shared Data**-> **Data Libraries**.

#  Hands-on:

## 1. BLUE/BLUP Calculator

* Best Linear Unbiased Estimates (BLUE)
* Best Linear Unbiased Prediction (BLUP)
* Estimation of random effects

### Getting the Data

**a. Go to Shared Data. Data Libraries . Test Dataset. Genomic Selection. BLUE/BLUP**

 ![datalib](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/getting%20datasets/datalib.png)

 ![test-dataset](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/2.png)

 ![dataset](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/3.png)

 ![import](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/4.png)

**b. Select “Phenotype_BLUP_BLUE-demo.tab”**

 ![to_hist](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/blueblup_data_import.png)

**c. Import to History.**

 ![](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/getting%20datasets/import_to_history.png)

**d. Click Green pop-up to start analyzing it.**

 ![](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/getting%20datasets/start_analyze.png)

**e. Our test dataset should now be at the history panel.**

![hist](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/5.png)


### Setting the tool Parameters

* Go to **Tools**-> **EIB: Genomic Selection**->**BLUE/BLUP calculator**

![blue-blup](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/7.png)

**Input File:**

> * Encoded Data: **Phenotype_BLUP_BLUE-demo.tab**

![input](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/input_file.png)

**Other Parameters:**

> * Design: **RCBD**

> * Replication Column:  **Name of experiment**

> * Genotype Column: **Sample Name in GBS**

> * Y Column: **GY**

> * Summarize by: **Management**

> * Report BLUE or BLUP in Summary: **BLUE**

**Output:**

> The output file contains a tabular file with the calculated BLUEs/BLUPs.

![output_1](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/out1.png)

> And a summary file 

![summary](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/blue-blup/out2.png)

## 2. GEBV Calculator

### Getting the Data

**a. Go to Shared Data. Data Libraries . Test Dataset. Genomic Selection. GEBV **

**b. Select all dataset.**

![1](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/1.png)

**c. Import to History.**

![2](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/2.png)

**d. Start analyzing your data.**

![3](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/3.png)

**e. Datasets should now be in the history panel.**

![4](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/4.png)

### Setting the tool Parameters

* Go to **Tools**-> **EIB: Genomic Selection**->**GEBV calculator**

![9](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/9.png)

### Input Files:

* a. Tabular file with the lines and their corresponding BLUEs/BLUPs.

![input](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/8.png)

* b. The genotype file must have the markers as the column names.

![genotype](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/7.png)

### Parameters:

![10](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/10.png)

> * Input Phenotype File: **Phenotype_GEBV-10foldcrossvaldiation-demo.txt**

> * Column Header Containing the Sample Names: **Sample Name in GBS Data**

> * Column headers for phenotypes: **Manual selection of column headers**

> * Column Header Containing the First Phenotype: **GY_blue**

> * Column Header Containing the Last Phenotype: **GY_blue**

> * Response type: **Gaussian**

> * Incidence Matrix: **Genotype Matrix**

> * Model: **Bayesian Ridge Regression**

> * No Cross Validation

### Output:

> You will get a tabular file containing the **observed values** vs the **predicted values**.

![no_crossvalidation](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/11.png)

* Running GEBV with 10-fold cross validation: 

![kfold](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/12.png)

* Output with cross validation

> The output will contain the randomization number and the correlation.

![gebv_10fold](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/GEBV/13.png)

Note that you can re-run the GEBV calculator on the same input files with varying models to see which model gives the best correlation. 

## 2. GEBV Calculator

**Getting the dataset:** Go to Shared Data. Data Libraries . Test Dataset. Genomic Selection. Cross Validation 

![cv_dataset](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2013_09_34-.png)

**Running the tool:**

![cv](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2012_52_55-.png)

**Input File**

* For cross validation, you will need a tabular file which contains your lines/individuals, their calculated BLUEs/BLUPs.  

![input1](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2013_09_57-.png)

* You will also need your numeric genotypes where the markers names are in the column header.

![input2](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2013_10_36-.png)

* Plus, a group membership file which could be from your population structure analysis. The rows must match to the lines/individuals in your phenotype file.

![input3](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2013_10_50-Galaxy%20_%20CropGalaxy.png)

**Output File**

* You will get a tabular file which contains the observed and the predicted phenotypes for each line/individuals. You may use Graphs visualization to plot the Observed vs Prediction values for each model. This allows you to evaluate which model will work best for your breeding population.

![output](https://github.com/venice-juanillas/Galaxy-for-Crops/blob/master/training%20materials/GS/images/cross%20validation/2020-07-15%2013_17_49-.png)
