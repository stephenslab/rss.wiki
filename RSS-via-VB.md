This page describes how to install the [MATLAB scripts](https://github.com/stephenslab/rss/tree/master/src_vb) that implement the variational Bayes (VB) algorithms to fit the RSS models.

The installation is completed by simply running [`install.m`](https://github.com/stephenslab/rss/blob/master/src_vb/install.m).

The output may look like this:
```matlab
>> run install.m
Building with 'gcc'.
MEX completed successfully.
Compilation of MEX files is complete.
```

After successfully running `install.m`, you will find a file `rss_varbvsr_update_matlab.mexa64` (in Linux), which is actually the workhorse here. 

If you have trouble installing these scripts, please open an [issue](https://github.com/stephenslab/rss/issues) and tell us the details of your compiling environment.