Welcome to the HSTdata wiki!
# Install Astroconda

## System requirement
Linux(Debian, Ubuntu···) or mac OS X.


## Step 1: Install Anaconda
Visit [here](https://www.anaconda.com/products/individual) to download the pkg file according to your system.
(Graphical Installer are recommended)

Note that `Anaconda` only provides the version of `Python3` now.

After installing, Check your ~/.bashrc (or ~/.zshrc) file to make sure `Anaconda` was set up correctly.

It should be similar to the following:

```shell

Mac:
export PATH="$HOME/anaconda3/bin:$PATH"

Linux:
export PATH="/user/username/anaconda3/bin"
```

## Step 2: Get AstroConda
Add the `astroconda` channel.

```Shell
conda config --add channels http://ssb.stsci.edu/astroconda
```

Now we will create a new environment that contains AstroConda’s `stsci` metapackage

```Shell
conda create -n astroconda stsci
```

and activate this new environment
```Shell
source activate astroconda
```

Check your conda environment now
```Shell
conda env list
```
The one with * is your current activation


# Configure CRDS (Calibration Reference Data System)

if [CRDS](https://hst-crds.stsci.edu/) not installed (suspicious after Step1),
```Shell
conda activate astroconda
pip install CRDS
```

Check by
```Shell
crds list --version
```

Then add these in your configure file (normally in the home directory, .zshrc or .bashrc)

```Shell
##=====================================CRDS=====================================###
export CRDS_SERVER_URL=https://hst-crds.stsci.edu   # or similar
export CRDS_PATH=${HOME}/crds_cache
export iref=${CRDS_PATH}/references/hst/iref/
export jref=${CRDS_PATH}/references/hst/jref/
export oref=${CRDS_PATH}/references/hst/oref/
export lref=${CRDS_PATH}/references/hst/lref/
export nref=${CRDS_PATH}/references/hst/nref/
export uref=${CRDS_PATH}/references/hst/uref/
##==========================================================================###
```

```Shell
crds bestrefs --update-bestrefs --sync-references=1 --files *raw.fits
```

# Calibration (take filter 07 as example)
## get *flc/*flt file
```Python
wfc3tools.calwf3('ibir07020_asn.fits')
```
![截屏2021-03-18 上午10.26.04.png](https://i.loli.net/2021/03/18/2IYLkOGai3bVfd6.png)

# Drizzle
```Python
tweakreg.TweakReg('*flc.fits',updatehdr=True,updatewcs=True,conv_width=3.5,threshold=30,peakmin=0,peakmax=20000)
```
```Python
astrodrizzle.AstroDrizzle('ibir07*flc.fits',output='F547N',driz_sep_bits='64,32',driz_cr_corr=True,static=True,static_sig=10,final_bits='64,32')
```
