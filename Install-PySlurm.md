Use these instructions to install PySlurm

```
#in BEE_Private repo location:
poetry shell
pip install Cython
cd ~/src
git clone https://github.com/PySlurm/pyslurm.git
cd pyslurm
git checkout 19.05.0
python setup.py build
python setup.py install
pip list
```