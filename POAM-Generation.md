# POAM Generation 
1. [Assumptions](#Assumptions)  
1. [Directory Input](#Directory-Input)  
1. [Single .CSV Input](#Single-Input)  

### Assumptions:  
1. Using `yasp.py`
1. Have any/all desired STIG Viewer exported .csv files available (same directory as script for this example)
   1. You can pass any directory to **yasp**, the .csv files do not have to be within script directory.
1. template.docx available (in same directory as script in this example)
   1. You can pass template.docx to **yasp** from any directory, simply pass the full path, the template does not have to be within script directory.  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_assumptions.PNG]]  
1. Fill out specific template.docx fields manually (organization, POC, section, and responsibility as they relate to your environment). The rest of the fields are populated by **yasp**, don't worry.  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_template.PNG]]  
  
## Directory-Input  
### Command:  
`python .\yasp.py --input . --poams .\template.docx`  
### Example (partial output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_multiple_example.PNG]]  
### Created POAM (page 1/2 output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_multiple_poam.PNG]]  
### Created POAMs (partial output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_output.PNG]]
  
## Single-Input  
### Command:  
`python .\yasp.py --input .\host_1.csv --poams .\template.docx`  
### Example (partial output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_single_example.PNG]]  
### Created POAM (page 2/2 output shown):  
[[https://github.com/ajhanisch/yet-another-stig-parser/blob/master/img/wiki_poam-generation_single_poam.PNG]]  