# _cctbx.xfel_ sources

If you have an account at LCLS and will use the LCLS computing resources, you can use the cctbx.xfel sources hosted at LCLS at /reg/g/cctbx/conda_build.  Simply add to your .bashrc file:

```
source /reg/g/cctbx/conda_build/miniconda2/etc/profile.d/conda.sh
conda activate myEnv
source /reg/g/cctbx/conda_build/build/setpaths.sh
```

Otherwise, you will need to follow the [conda setup instructions](https://exafel.github.io/docs/psana-cctbx-install), with these changes.

Step 11 should be:
```
python bootstrap.py hot --builder=dials
python bootstrap.py update --builder=dials
```

And step 12 should be:
```
python bootstrap.py build --builder=dials --with-python=`which python` --nproc=<# cores available for compile>
```

# Raw data files
XTC files are hosted at cxidb, [deposition 81](http://www.cxidb.org/id-81.html).  More on how to set them up will be added here when the paper goes live.
