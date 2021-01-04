# Problems encountered

The structure of the problem description follows the order of the `run.sh` file.
With a final paragraph for problems in general. 

## 1: Getting IDs
### A: data.$CHANGEME 
**FIX**: Change the data.$CHANGEME file in to data.[latest date].  

### B: Missing `./data/ids/*.ods` file
*PROBLEM*: There is no `./data/ids/*.ods` file.  
**FIX**: Create one with *excel* and enter in the first row and in the first column "PMCID".   

### C: Missing `old_pmcids.txt` file
**FIX**: [Nico's instruction] place the pmcids.txt file from the last run's data/ids into the current data/ids and rename it to old_pmcids.txt. Place the new .ods into the new data/ids, too


## 2: Running OGER
## 3: Running BIOBERT
## 4: 
## 5: 
## 6: 

## General
### Colliding python versions
*PROBLEM*: The covid project requires python 3.8 but BioBert runs with TensorFlow 1.15 which is only available in python 3.7.  