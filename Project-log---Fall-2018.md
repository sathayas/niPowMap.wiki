# Week of October 3
***

## Image data I/O
### MATLAB
To read an image data file (with **`.nii.gz`** or **`.nii`** extension),
```
[V,X] = pm_read_vol(<image file name.nii.gz>);
```
where **`V`** contains the image header information, and **`X`** is the image array.

### Python
To read an image data file,
```python
import numpy as np
import nibabel as nib
...
nii = nib.load(<image file name.nii.gz>)
X_nii = nii.get_data()
```

### *Task*
1. Read **`tstat1.nii.gz`** and **`mask.nii.gz`** in both MATLAB and Python. Compare the size of the array, intensities from a few randomly chosen voxels.

## Volume, surface area calculation
### MATLAB
The function **`pm_est_resels.m`** calculates the volume information of a binary mask image. It takes two inputs: **fwhm_info** and the file name for the mask image. Then it returns a 4D vector with these elements:
  * Euler characteristics: Number of blobs minus number of holes
  * Linear diameter
  * Surface area
  * Volume

### *Task*
1. Try `pm_est_resels.m` function with the mask image `mask.nii.gz`. You can use `fwhm_info = [1 1 1]`. 