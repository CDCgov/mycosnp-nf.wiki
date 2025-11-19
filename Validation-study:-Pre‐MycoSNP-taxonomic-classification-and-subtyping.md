# Table of Contents
- [Datasets](#datasets)
- [Pre-MycoSNP workflow diagram](#pre-mycosnp-workflow-diagram)
- [Workflow/tool versions used in validation study](#workflowtool-versions-used-in-validation-study)
- [_Candida auris_ clade typing validation](#candida-auris-clade-typing-validation)
  - [Dataset summary and comparison to dataset from Chow 2020](#dataset-summary-and-comparison-to-dataset-from-chow-2020)
    - [Breakdown by clade](#breakdown-by-clade)
  - [_C. auris_ clade typing accuracy, by assembler and genome comparison tool](#c-auris-clade-typing-accuracy-by-assembler-and-genome-comparison-tool)
    - [Assembly stats](#assembly-stats)
  - [Average nucleotide identity (ANI) for correct clade predictions, by assembler and genome comparison tool](#average-nucleotide-identity-ani-for-correct-clade-predictions-by-assembler-and-genome-comparison-tool)
  - [Determining ANI threshold for clade separation with ROC analysis](#determining-ani-threshold-for-clade-separation-with-roc-analysis)
    - [Results: SKESA + sourmash (k=31)](#results-skesa--sourmash-k31)
  - [Summary](#summary)
- [Taxonomic classification of other common fungi](#taxonomic-classification-of-other-common-fungi)
  - [Classification accuracy, by assembly tool](#classification-accuracy-by-assembly-tool)
    - [Assembly stats](#assembly-stats-1)
    - [Characterization of SKESA results](#characterization-of-skesa-results)
  - [Summary](#summary-1)


# Datasets
_Candida auris_ clade typing validation: [c_auris_dataset_may2025.csv](https://github.com/user-attachments/files/20214425/c_auris_dataset_may2025.csv)  
Other common fungi: [other_common_fungi_dataset_may2025.csv](https://github.com/user-attachments/files/20373492/other_common_fungi_dataset_may2025.csv)

# Pre-MycoSNP workflow diagram
<img width="275" alt="Pre-MycoSNP workflow diagram" src="https://github.com/user-attachments/assets/e8a98fc5-925a-4787-8c76-204cf27c50d1" />

# Workflow/tool versions used in validation study
- [CDCgov/mycosnp-nf](https://github.com/CDCgov/mycosnp-nf): v1.6.2
- [Shovill](https://github.com/tseemann/shovill) container: `quay.io/staphb/shovill:1.1.0-2022Dec`
  - [MEGAHIT](https://github.com/voutcn/megahit): v1.1.3
  - [SPAdes](https://github.com/ablab/spades): v3.15.5
  - [SKESA](https://github.com/ncbi/SKESA): v2.3.0
- [GAMBIT](https://github.com/jlumpe/gambit) v1.1.0
- [sourmash](https://github.com/sourmash-bio/sourmash): v4.8.14
- [Mash](https://github.com/marbl/Mash): v2.3

# _Candida auris_ clade typing validation
## Dataset summary and comparison to dataset from [Chow 2020](https://doi.org/10.1128/mbio.03364-19)
<img src="https://github.com/user-attachments/assets/1b5117c4-facf-4577-a924-811f943db683" width="400">

### Breakdown by clade
<img src="https://github.com/user-attachments/assets/38b10886-803d-4fa7-84bb-82159ce509c6" width="150">

## _C. auris_ clade typing accuracy, by assembler and genome comparison tool
<img width="800" alt="C. auris clade typing accuracy by tool" src="https://github.com/user-attachments/assets/bf6130eb-0a2a-4259-95cc-8d4057020ac2" />

_Note: SKESA, sourmash, and k=31 highlighted in green because they were selected as the defaults for the Pre-MycoSNP workflow._

### Assembly stats
<img width="325" alt="C. auris assembly stats" src="https://github.com/user-attachments/assets/67714af7-9865-4362-9bf8-e343a0c6dccf" />

## Average nucleotide identity (ANI) for correct clade predictions, by assembler and genome comparison tool
<img width="675" alt="C. auris boxplots" src="https://github.com/user-attachments/assets/cc5011ab-9b8a-44a0-9982-9d37d79c19b4" />

## Determining ANI threshold for clade separation with ROC analysis
```
True positive: ANI > threshold, isolates same clade
False positive: ANI > threshold, isolates different clades
True negative: ANI < threshold, isolates different clades
False negative: ANI < threshold, isolates same clade

TPR (True Positive Rate) = sensitivity
FPR (False Positive Rate) = 1 - specificity
Youden's index = TPR - FPR
```
### Results: SKESA + sourmash (k=31)
<img width="350" alt="C. auris ROC analysis" src="https://github.com/user-attachments/assets/5184a898-4887-4ef6-890a-fe5f6e31c33c" />

## Summary
- Of the isolates that were classified by GAMBIT as _C. auris_, 100% were assigned to the correct clade by both sourmash and mash, regardless of assembly tool.
- Sourmash has the advantage over mash, since it has built-in ANI estimation functionality, so sourmash (at default k=31) was selected as the genome comparison tool used in the Pre-MycoSNP workflow.
- MEGAHIT and SKESA assemblies performed identically for _C. auris_ clade typing. SKESA was selected as the default assembler for the Pre-MycoSNP workflow since assembly metrics for SKESA were better than MEGAHIT, and users tend to be more familiar with SKESA. Any of the three assemblers tested can be chosen with the `--assembler` parameter.
- 99.7% ANI appears to be a robust threshold for _C. auris_ clade separation.


# Taxonomic classification of other common fungi
## Classification accuracy, by assembly tool
<a href="https://github.com/user-attachments/assets/567360fd-10c8-4c82-9c90-28866c8a5f72">
  <img src="https://github.com/user-attachments/assets/567360fd-10c8-4c82-9c90-28866c8a5f72" alt="Other fungi tables">
</a>

### Assembly stats
<img width="550" alt="Other fungi assembly stats" src="https://github.com/user-attachments/assets/0806d0db-0236-4781-9644-945f6e4a9833" />

### Characterization of SKESA results
<img width="900" alt="Other fungi - characterization of SKESA results" src="https://github.com/user-attachments/assets/94067901-a5e6-4560-ab64-4c62231b3bdc" />

## Summary
- SKESA and MEGAHIT assemblies performed better than SPAdes assemblies for taxonomic classification of other common fungi.
- Number of samples where workflow provided incorrect taxonomic information:
  - MEGAHIT: 10
  - SKESA: 11
  - SPAdes: 11