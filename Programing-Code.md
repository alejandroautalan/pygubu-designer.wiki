# Steps

1. If you plan to make significant changes, create a new [Issues](https://github.com/alejandroautalan/pygubu-designer/issues) or comment on a current issue. State your intentions and let the owner of this repo have an opportunity to comment.

2. Clone the repository in your GitHub account.

3. Prepare the environment on your computer.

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

4. Do Pull Request with git and in your comment include a reference to any relevant [Issues](https://github.com/alejandroautalan/pygubu-designer/issues).
