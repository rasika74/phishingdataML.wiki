# Setting up the environment 

Install Python 3.12.4 from https://www.python.org/downloads/ 

Install Pycharm from https://www.jetbrains.com/pycharm/download/?section=windows#section=windows

OR
Install Jupyter Lab from https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html

Clone the project to working folder.

# Install Libraries

Use pip to install python libraries required for the project.

Installing collected packages: pytz, tzdata, numpy, pandas 
pip install pandas Successfully 
installed numpy-2.0.0 pandas-2.2.2 pytz-2024.1 tzdata-2024.1

Installing collected packages: pyparsing, pillow, kiwisolver, fonttools, cycler, contourpy, matplotlib 
pip install matplotlib 
Successfully installed contourpy-1.2.1 cycler-0.12.1 fonttools-4.53.0 kiwisolver-1.4.5 matplotlib-3.9.0 pillow-10.3.0 pyparsing-3.1.2

Installing collected packages: seaborn 
pip install seaborn 
Successfully installed seaborn-0.13.2

# Dataset
Primary phishing data set used in this project is at: https://archive.ics.uci.edu/dataset/327/phishing+websites
Dataset is in .arff format. Dataset is converted to .csv format prior to loading. convertarfftocsv.ipynb python file is used to conver the .arff file .csv

## Random Forest Classifier : https://github.com/rasika74/phishingdataML/wiki/Random-Forest-Classifier 

