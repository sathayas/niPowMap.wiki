# pm_uc_RF testing
## MATLAB
>> pm_uc_RF(0.05,[1,28], 'T', [47 -109.416922663253	15495.5776301671 288678.000000000],1)

ans =

    8.7045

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

### **nii = nib.load(`tstat1.nii.gz`)**
```
data shape (91, 109, 91)
affine: 
[[  -2.    0.    0.   90.]
 [   0.    2.    0. -126.]
 [   0.    0.    2.  -72.]
 [   0.    0.    0.    1.]]
metadata:
<class 'nibabel.nifti1.Nifti1Header'> object, endian='<'
sizeof_hdr      : 348
data_type       : b''
db_name         : b''
extents         : 0
session_error   : 0
regular         : b'r'
dim_info        : 0
dim             : [  3  91 109  91   1   1   1   1]
intent_p1       : 0.0
intent_p2       : 0.0
intent_p3       : 0.0
intent_code     : t test
datatype        : float32
bitpix          : 32
slice_start     : 0
pixdim          : [-1.  2.  2.  2.  1.  0.  0.  0.]
vox_offset      : 0.0
scl_slope       : nan
scl_inter       : nan
slice_end       : 0
slice_code      : unknown
xyzt_units      : 10
cal_max         : 10.15103
cal_min         : -10.756534
slice_duration  : 0.0
toffset         : 0.0
glmax           : 0
glmin           : 0
descrip         : b'FSL5.0'
aux_file        : b''
qform_code      : mni
sform_code      : mni
quatern_b       : 0.0
quatern_c       : 1.0
quatern_d       : 0.0
qoffset_x       : 90.0
qoffset_y       : -126.0
qoffset_z       : -72.0
srow_x          : [-2.  0.  0. 90.]
srow_y          : [   0.    2.    0. -126.]
srow_z          : [  0.   0.   2. -72.]
intent_name     : b''
magic           : b'n+1'
----------------------------------------------------------------------------------------------------------------
### MATLAB
       sizeof_hdr: 348
        data_type: ''
          db_name: ''
          extents: 0
    session_error: 0
          regular: 'r'
         dim_info: 0               
               dim: [3 91 109 91 1 1 1 1]
         intent_p1: 0
         intent_p2: 0
         intent_p3: 0
       intent_code: 3
          datatype: 16
            bitpix: 32
       slice_start: 0
            pixdim: [1 2 2 2 1 0 0 0]
        vox_offset: 352
         scl_slope: 1
         scl_inter: 0
         slice_end: 0
        slice_code: 0
        xyzt_units: 10
           cal_max: 10.1510
           cal_min: -10.7565
    slice_duration: 0
           toffset: 0
             glmax: 10.1510
             glmin: -10.7565
        descrip: 'FSL5.0'
       aux_file: ''
     qform_code: 0
     sform_code: 0
      quatern_b: 0
      quatern_c: 1
      quatern_d: 0
      qoffset_x: 90
      qoffset_y: -126
      qoffset_z: -72
         srow_x: [-2 0 0 90]
         srow_y: [0 2 0 -126]
         srow_z: [0 0 2 -72]
    intent_name: ''
          magic: 'n+1'
     originator: [46 64 37 0 -32768]
     rot_orient: [1 2 3]
    flip_orient: [3 0 0]
```
### **nii = nib.load(`mask.nii.gz`)**
```
data shape (91, 109, 91)
affine: 
[[  -2.    0.    0.   90.]
 [   0.    2.    0. -126.]
 [   0.    0.    2.  -72.]
 [   0.    0.    0.    1.]]
metadata:
<class 'nibabel.nifti1.Nifti1Header'> object, endian='<'
sizeof_hdr      : 348
data_type       : b''
db_name         : b''
extents         : 0
session_error   : 0
regular         : b'r'
dim_info        : 0
dim             : [  3  91 109  91   1   1   1   1]
intent_p1       : 0.0
intent_p2       : 0.0
intent_p3       : 0.0
intent_code     : none
datatype        : float32
bitpix          : 32
slice_start     : 0
pixdim          : [-1.   2.   2.   2.   2.5  0.   0.   0. ]
vox_offset      : 0.0
scl_slope       : nan
scl_inter       : nan
slice_end       : 0
slice_code      : unknown
xyzt_units      : 10
cal_max         : 0.0
cal_min         : 0.0
slice_duration  : 0.0
toffset         : 0.0
glmax           : 0
glmin           : 0
descrip         : b'FSL5.0'
aux_file        : b''
qform_code      : mni
sform_code      : mni
quatern_b       : 0.0
quatern_c       : 1.0
quatern_d       : 0.0
qoffset_x       : 90.0
qoffset_y       : -126.0
qoffset_z       : -72.0
srow_x          : [-2.  0.  0. 90.]
srow_y          : [   0.    2.    0. -126.]
srow_z          : [  0.   0.   2. -72.]
intent_name     : b''
magic           : b'n+1'
----------------------------------------------------------------------------------------------------------------
### MATLAB
       sizeof_hdr: 348
        data_type: ''
          db_name: ''
          extents: 0
    session_error: 0
          regular: 'r'
         dim_info: 0
               dim: [3 91 109 91 1 1 1 1]
         intent_p1: 0
         intent_p2: 0
         intent_p3: 0
       intent_code: 0
          datatype: 16
            bitpix: 32
       slice_start: 0
            pixdim: [1 2 2 2 2.5000 0 0 0]
        vox_offset: 352
         scl_slope: 1
         scl_inter: 0
         slice_end: 0
        slice_code: 0
        xyzt_units: 10
           cal_max: 0
           cal_min: 0
    slice_duration: 0
           toffset: 0
             glmax: 1
             glmin: 0
        descrip: 'FSL5.0'
       aux_file: ''
     qform_code: 0
     sform_code: 0
      quatern_b: 0
      quatern_c: 1
      quatern_d: 0
      qoffset_x: 90
      qoffset_y: -126
      qoffset_z: -72
         srow_x: [-2 0 0 90]
         srow_y: [0 2 0 -126]
         srow_z: [0 0 2 -72]
    intent_name: ''
          magic: 'n+1'
     originator: [46 64 37 0 -32768]
     rot_orient: [1 2 3]
    flip_orient: [3 0 0]
```
## Volume, surface area calculation
### MATLAB
The function **`pm_est_resels.m`** calculates the volume information of a binary mask image. It takes two inputs: **fwhm_info** and the file name for the mask image. Then it returns a 4D vector with these elements:
  * Euler characteristics: Number of blobs minus number of holes
  * Linear diameter
  * Surface area
  * Volume

### *Task*
1. Try `pm_est_resels.m` function with the mask image `mask.nii.gz`. You can use `fwhm_info = [1 1 1]`. 
```
[47	-109.416922663253	15495.5776301671	288678.000000000]
```

# Week of October 17
***

## Search for a Python library

The goal is to calculate the volume and surface area using a Python library. I did a very very brief research in the past, and there are some libraries that sound promising, including `skimage`, `trimesh`, `meshpy`, etc.

## Plotpy
### create an plotly animation with slider that cycles through MRI cross-sections of a human brain.
https://plot.ly/python/visualizing-mri-volume-slices/

## Matplotlib (+ skimage + numpy)
### Matplotlib's event handler API to display the slices of an MRI data set.
https://www.datacamp.com/community/tutorials/matplotlib-3d-volumetric-data
https://ugoproto.github.io/ugo_py_doc/Viewing+3D+Volumetric+Data+With+Matplotlib/

