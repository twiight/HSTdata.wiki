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

