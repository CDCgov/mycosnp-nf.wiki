## 🚧 Under construction 🚧

# Datasets
_Candida auris_ clade typing validation: [c_auris_dataset_may2025.csv](https://github.com/user-attachments/files/20214425/c_auris_dataset_may2025.csv)  
Other common fungi: [other_common_fungi_dataset_may2025.csv](https://github.com/user-attachments/files/20373492/other_common_fungi_dataset_may2025.csv)

# _Candida auris_ clade typing validation
## Dataset summary and comparison to dataset from [Chow 2020](https://doi.org/10.1128/mbio.03364-19)
<img src="https://github.com/user-attachments/assets/1b5117c4-facf-4577-a924-811f943db683" width="400">

### Breakdown by clade
<img src="https://github.com/user-attachments/assets/38b10886-803d-4fa7-84bb-82159ce509c6" width="175">

## _C. auris_ clade typing accuracy, by assembler and genome comparison tool
<img src="https://github.com/user-attachments/assets/9031869f-71c2-4ca5-a711-2aac39dd16a8" width="675">

### Assembly stats
<img width="350" alt="C. auris assembly stats" src="https://github.com/user-attachments/assets/97ea1497-3632-49fb-bc72-c50caa813539" />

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
<img width="350" alt="C. auris ROC analysis" src="https://github.com/user-attachments/assets/5184a898-4887-4ef6-890a-fe5f6e31c33c" />

## Summary
- Of the isolates that were classified by GAMBIT as _C. auris_, 100% were assigned to the correct clade by both sourmash and mash, regardless of assembly tool.
- Sourmash has the advantage over mash, since it has built-in ANI estimation functionality, so sourmash (at default k=31) was selected as the genome comparison tool used in the Pre-MycoSNP workflow.
- MEGAHIT and SKESA performed identically for _C. auris_ clade typing. SKESA was selected as the default assembler for the Pre-MycoSNP workflow since assembly metrics for SKESA were better than MEGAHIT, and users tend to be more familiar with SKESA. Any of the three assemblers tested can be chosen with the `--assembler` parameter.
- 99.7% ANI appears to be a robust threshold for C. auris clade separation.


# Taxonomic classification of other common clinical and environmental fungi
## Classification accuracy, by assembly tool
### Species that are in GAMBIT database (359/399 samples)
<img width="600" src="https://github.com/user-attachments/assets/d68393bb-3256-4b04-a618-c0fdb41e6708" />

### Species that are NOT in GAMBIT database (40/399 samples)
<img width="600" src="https://github.com/user-attachments/assets/e73f8b8a-ba0d-4c63-8cc2-8625837aa781" />

### Assembly stats
<img width="550" alt="Other fungi assembly stats" src="https://github.com/user-attachments/assets/0806d0db-0236-4781-9644-945f6e4a9833" />

## Summary
- SKESA and MEGAHIT performed better than SPAdes.
- For the SKESA workflow, a total of 11 samples resulted in incorrect taxonomic information.