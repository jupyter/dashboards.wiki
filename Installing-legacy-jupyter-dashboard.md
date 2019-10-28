# **IMPORTANT**: jupyter-dashboard is not supported anymore, use the notes below **if and only if** you need jupyter-dashboards for running legacy applications. For developing new applications, we recommend [voila](https://github.com/voila-dashboards/voila) that can be installed with up-to-date conda distribution or pip.

To run jupyter-dashboards you will need to use [anaconda3 4.4.0](https://repo.continuum.io/archive/Anaconda3-4.4.0-Linux-x86_64.sh#3301b37e402f3ff3df216fe0458f1e6a4ccbb7e67b4d626eae9651de5ea3ab63) (Python 3).

Download anaconda and install it

```
$ curl -O https://repo.continuum.io/archive/Anaconda3-4.4.0-Linux-x86_64.sh#3301b37e402f3ff3df216fe0458f1e6a4ccbb7e67b4d626eae9651de5ea3ab63
$ sh Anaconda3-4.4.0-Linux-x86_64.sh
```

Add coda-forge channel and install jupyter_dashboards:

```
conda config --add channels conda-forge
conda install jupyter_dashboards
```

Enable jupyter extensions:

```
jupyter nbextension enable jupyter_dashboards --py --sys-prefix
```

Run jupyter notebook:
```
jupyter notebook
```

You can browse to [notebooks](https://github.com/jupyter-attic/dashboards/tree/master/etc/notebooks) directory to open some example notebooks.



