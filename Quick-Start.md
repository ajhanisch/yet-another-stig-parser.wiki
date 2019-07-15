# Initial Setup
No installation is needed in order to get a copy of the project up and running if you utilize either of the following provided: 
- Windows: `yasp.exe`
- Linux: `yasp`

If you utilize the standard `yasp.py` file, you will need to have >= Python 3.6.X installed in your environment along with the dependencies within the `requirements.txt` file.

The following will install all required dependencies.
```python
pip install -r requirements.txt
```

Running `python3.6 yasp.py -h` will bring up the YASP help menu.
```
usage: yasp.py [-h] [--input [dir | .csv]] [--output {excel}] [--version]

Program to perform extraction from .csv STIG Viewer files and creates
customized output.

optional arguments:
  -h, --help            show this help message and exit
  --output {excel}, -o {excel}
                        output summary from parsed files.
  --version, -v         show program's version number and exit

Required:
  Ensure to use all of these parameters to run [yasp.py] successfully.

  --input [dir | .csv], -i [dir | .csv]
                        Directory that contains the .csv file(s) exported from
                        STIG Viewer results or an individual .csv file.
```