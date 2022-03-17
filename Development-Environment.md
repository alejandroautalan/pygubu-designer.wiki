# Preparation

```bash
# Open a **GitBash** console:
# Right-click on Desktop (or the folder you want), click open GitBash here.

# This is the python version installed here
$ python --version
Python 3.8.5

# Create a project folder
mkdir mypygubu-project
cd mypygubu-project

# Create a virtual environment called venv
python -m venv venv

# activate virtual environment
source ./venv/Scripts/activate

# clone pygubu-designer repository (Or your own fork of pygubu-designer repo)
git clone https://github.com/alejandroautalan/pygubu-designer.git

# Change to pygubu-designer folder, and install it in developer mode
cd pygubu-designer
pip install -e ./

# generate PO files for developer mode
./pygubudesigner.sh msgf

# Run designer
python -m pygubudesigner
```
