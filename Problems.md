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

### A: Missing `./oger/vocab/` folder
*PROBLEM*: The vocab folder in `./oger/` is missing.   
**QUICK-FIX**: I downloaded the `vocab/` from Lenz `OGER+BioBERT-inference` project on `srv/scratch1` which is located at: `/srv/scratch1/furrer/OGER+BioBERT-inference/oger`

### B: Data housekeeping throws errors
*PROBLEM*: The first time you run the data housekeeping it will throw errors.  
**QUICK-FIX**: Run it twice.


## 3: Running BIOBERT

### A: Missing `./biobert/modeling.py` and `./biobert/tokenization.py` files.
**QUICK-FIX**: I downloaded the `./biobert/modeling.py` and `./biobert/tokenization.py` files from Lenz `OGER+BioBERT-inference` project on `srv/scratch1` which is located at: `/srv/scratch1/furrer/OGER+BioBERT-inference/biobert`

### B: TensorFlow dependency is not mentioned in the Pipfile.
**FIX**: Install TensorFlow 1.X (recommended 1.15.0). 

### C: Keras dependency is not mentioned in the Pipfile.
**FIX**: Install Keras 2.3.1. 

### D: Missing `biobert/common` folder.
**QUICK-FIX**: I downloaded the `./biobert/common` folder from Lenz `OGER+BioBERT-inference` project on `srv/scratch1` which is located at: `/srv/scratch1/furrer/OGER+BioBERT-inference/biobert/common`

### E: Missing `./data/oger_pmc/CHEBI.conll` file
**FIX**: ???


### F: Run it on a GPU.
**QUICK-FIX**: Install use miniconda and install `conda install --name ogerbb -c anaconda tensorflow-gpu=1.15.0`

## 4: 

## 5: MERGING
### A: Wrong OGER path in OGER settings 
**FIX**: 
 1. Set the path in the `oger/oger-settings-all.ini` file to `colic = [DIRECTORY OF THE COVID REPRO]`
 2. Set the path in the `oger-settings-pubannotation.ini` file to `colic = [DIRECTORY OF THE COVID REPRO]`
 3. Set the path in the `oger-postfilter-all.ini` file to `colic = [DIRECTORY OF THE COVID REPRO]`

## 6: 

## General
### Colliding python versions
*PROBLEM*: The covid project requires python 3.8 but BioBert runs with TensorFlow 1.15 which is only available in python 3.7.    
**QUICK-FIX**: Use python 3.7