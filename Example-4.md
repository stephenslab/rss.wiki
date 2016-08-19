### Example 4: Fit the RSS model via VB

#### Overview

This example illustrates how to fit an RSS-BVSR model using variational Bayes (VB) approximation. 

Based on the theoretical derivations, we further set the input values of `se` and `R` such that the VB analysis of summary-level data is equivalent to the VB analysis of individual-level data ([Carbonetto and Stephens, 2012](https://projecteuclid.org/euclid.ba/1339616726)). Hence, this example provides an *in silico* sanity check for our theoretical work. 

#### Details

The summary-level data are computed from a simulated GWAS dataset. The GWAS data are simulated by [`enrich_datamaker.m
`](https://github.com/stephenslab/rss/blob/master/misc/enrich_datamaker.m), which makes "signal-enriched" data based on the gene set. Specifically, SNPs outside the gene set are selected to be causal ones with probability `10^theta0`, whereas SNPs inside the gene set are selected with a higher probability `10^(theta0+theta)`, where `theta>0`. For more details, see [Carbonetto and Stephens (2013)](http://journals.plos.org/plosgenetics/article?id=10.1371%2Fjournal.pgen.1003770). 

After generating the data, we feed the individual-level and summary-level data to [`varbvs`](https://github.com/pcarbo/varbvs) and [`rss-varbvsr`](https://github.com/stephenslab/rss/tree/master/src_vb) respectively, and then compare the VB output from these two methods.

**To reproduce results of Example 4, please use [example4.m](https://github.com/stephenslab/rss/blob/master/examples/example4.m).**

Before running [example4.m](https://github.com/stephenslab/rss/blob/master/examples/example4.m), please make sure the [VB subroutines](https://github.com/stephenslab/rss/tree/master/src_vb) of RSS are installed. See instructions [here](https://github.com/stephenslab/rss/wiki/RSS-via-VB).

#### Step-by-step illustration

**Step 1**. [Download](https://uchicago.box.com/v/example4) the input data `genotype.mat` and `AH_chr16.mat` for `enrich_datamaker.m`. Please contact us if you have trouble accessing this file.

**Step 2**. Install the `MATLAB` implementation of [`varbvs`](https://github.com/pcarbo/varbvs). Please follow the instruction [here](https://github.com/pcarbo/varbvs/tree/master/varbvs-MATLAB#large-scale-bayesian-variable-selection-for-matlab). After the installation, add `varbvs` to the search path (see the example below).
```matlab
addpath('/home/xiangzhu/varbvs-master/varbvs-MATLAB/');
```

**Step 3**. Extract the SNPs that inside the gene set. This step is where we need the input data [`AH_chr16.mat`](https://uchicago.box.com/v/example4). The index of SNPs inside the gene set is stored as `snps`.
```matlab
AH    = matfile('AH_chr16.mat');
H     = AH.H; % hypothesis matrix 3323x3160
A     = AH.A; % annotation matrix 12758x3323
paths = find(H(:,end)); % signal transduction (Biosystem, Reactome)
snps  = find(sum(A(:,paths),2)); % index of variants inside the pathway
```

**Step 4**. Simulate the enriched dataset. In addition to `genotype.mat` and `AH_chr16.mat`, four more input data are required. You can provide them through keyboard.

```matlab
% set the number of replications
prompt = 'What is the number of replications? ';
Nrep   = input(prompt);

% set the genome-wide log-odds 
prompt1 = 'What is the genome-wide log-odds? ';
theta0  = input(prompt1);

% set the log-fold enrichment
prompt2 = 'What is the log-fold enrichment? ';
theta   = input(prompt2);

% set the true pve
prompt3 = 'What is the pve (between 0 and 1)? ';
pve = input(prompt3);
``` 
**Step 5**. Run `varbvs` on the individual-level genotypes and phenotypes.

