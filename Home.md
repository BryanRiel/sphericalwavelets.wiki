## Downloading the source code

The Python source code for the spherical wavelet decomposition can be found on GitHub at:

https://github.com/BryanRiel/sphericalwavelets

You can use git to clone the repository:

``git clone https://github.com/BryanRiel/sphericalwavelets.git``

You must then include the source directory in your ''PYTHONPATH'':

``export PYTHONPATH=/location/of/sphericalwavelets/src:$PYTHONPATH``

In the following sections, we will go over the set up required to run the code for an example of a GPS velocity field of Southern California. Note that all of the data shown here can be found in the ``test`` subdirectory.

## Prerequisites

You will need a modern version of Python 3 to run the code (3.4+ recommended). It will need the ``numpy``, ``matplotlib``, ``scipy``, and ``scikit-learn`` modules. These can be installed using Macports for Mac or ``apt-get`` on Linux systems. An example installation process for Macs is the following:

```
sudo port install python34
sudo port install py34-numpy
sudo port install py34-matplotlib
sudo port install py34-matplotlib-basemap
sudo port install py34-scipy
sudo port install py34-scikit-learn
```

## Setting up your data 

Generally, you will need a text file containing station name, latitude and longitude, and east/north/up velocity components with 1-sigma uncertainties. You will need to set up a configuration file (.cfg) to pass processing options to the code. An example of a processing configuration file is the following:

```
; Define the filenames
[filenames]
input = cmm4_velocities.txt
griddir = subgrids_cmmm4_01
output = waveletCoeffs.h5
format = name lon lat east north up sigma_east sigma_north sigma_up

; Define the wavelet
[wavelet]
type = poisson          ; valid entries are dog or poisson
mporder = 2             ; multipole order (used only for type = poisson)

; Define the maximum and minimum wavelet scales we wish to analyze
; Also specify a bounding box to subset data
[scales]
max = 9
min = 0
nthresh = 3
latmin = 33.5
latmax = 34.5
lonmin = -119.0
lonmax = -117.0

; Parameters for the solver
[solver]
xval = kfold            ; valid entries are fixed, kfold, or gcv
penalty = 10            ; global fixed penalty parameter (for xval = fixed)
reg = l2                ; type of regularization: l1 or l2
```

With the above configuration, our velocity data is stored in the file ``cmm4_velocities.txt``, and the column layout is specified using the ``format`` key. The key ``griddir`` specifies the location of the previously generated wavelet grids for the study area. The output parameters will be saved in the HDF5 file ``waveletCoeffs.h5``. We have specified that we want to use ``poisson`` wavelets with an ``mporder`` of 2. The maximum and minimum scale is 9 and 0, respectively. ``nthresh`` is the minimum number of GPS points required within the coverage of wavelet to keep it in the inversion. Additionally, we have supplied a bounding box using the ``latmin``, ``latmax``, ``lonmin``, and ``lonmax`` keys to subset stations that fall within that box. If these are omitted, then all stations will be included in the inversion. Finally, we have specified that we are using ``kfold`` cross-validation. If we had selected ``fixed`` for ``xval``, then a ``penalty`` of 10 will be used. Finally, we will be using an L2 regularization scheme.

## Estimating wavelet coefficients

We can now run the main inversion script, ``EstimateCoefficients.py``, using the configuration saved in the file ``proc.cfg``:

```
EstimateCoefficients.py proc.cfg
```

The wavelet coefficients will be saved in the output file specified in the configuration file. Also, if ``kfold`` or ``gcv`` cross-validation was specified, images of the cross-validation performance will be generated.

## Viewing results and generating output grids 

The script ``ViewFields.py`` will read in the estimated wavelet coefficients and handle visualization of the results. Additionally, it can generate grids in both HDF5 and Matlab formats in case you want to view the results with your own Matlab scripts. We will first need to set up a plotting configuration file:

```
; Output and input files
[filenames]
input = waveletCoeffs.h5
output = strainField.png

; What do we want to plot: valid options are
; 'stations', 'quiver', 'horizontals', 'verticals', 'strain', 'dilatation',
; 'rotation_sphere', 'rotation_tilt'
; (Note: for last 6, must also include 'fields')
[tasks]
fields
quiver
quiver_model
strain
save_mat

; Define the maximum and minimum wavelet scales we wish to plot
[scales]
min = 0
max = 9

; Some output image options
[im_opts]
dpi = 300
Nlat = 300          ; number of latitude points to compute velocity field grid
Nlon = 300          ; number of longitude points to compute velocity field grid
dx = 750.0          ; output map resolution in meters of continuous fields

; Finally, if we want to output binary data, specify filenames here
[save_binary]
filename = ContinuousVelocityField.mat
```

With these options, we will generate an image showing a continuous strain field (``strain``) with white arrows corresponding to the input data (``quiver``), and black arrows corresponding to the modeled data (``quiver_model``). Additonally, we will output the grids and other relevant variables to a Matlab ``.mat`` file. The grid dimensions are specified using ``Nlat`` and ``Nlon``.

Once we saved the plotting configuration to a file (``plot.cfg``), we can run the visualization and grid generation using:

```
ViewFields.py proc.cfg plot.cfg
```

It is important to note that the first time ``ViewFields.py`` is run for your data, it will generate a file called ``uniformGrids_<qmin>_<qmax>.h5`` which contains the design matrices for the continuous grid. Any subsequent calls will simply read from that file instead of re-computing the grid matrices in order to save time.