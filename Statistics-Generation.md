# Statistics Generation 
1. [Assumptions](#Assumptions)  
1. [Directory Input](#Directory-Input)  
1. [Single .CSV Input](#Single-Input)  

### Assumptions:  
1. Using `yasp.py`
1. Have any/all desired STIG Viewer exported .csv files available (same directory as script for this example)
   1. You can pass any directory to **yasp**, the .csv files do not have to be within script directory.  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_assumptions.PNG]]  
  
## Directory-Input  
### Command:  
`python .\yasp.py --input . --stats`  
### Example (partial output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_stats-generation_multiple_example.PNG]]  
  
## Single-Input  
### Command:  
`python .\yasp.py --input .\host_1.csv --stats`  
### Example (partial output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_stats-generation_single_example.PNG]]  